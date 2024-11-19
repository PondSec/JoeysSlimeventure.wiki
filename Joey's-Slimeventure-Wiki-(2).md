## 6. Tipps & Tricks

- **Gesundheit erhöhen**: Suche nach Heiltränken in Truhen und bei besiegten Feinden.
- **Effektive Angriffe**: Nutze Joeys Spezialangriff, um Gruppen von Feinden schnell zu besiegen.
- **Versteckte Schätze**: Achte auf versteckte Bereiche in den Leveln, die oft mächtige Upgrades oder Heilgegenstände enthalten.

---

## Zusätzliche Code-Referenzen

### Pause-Menü
```gdscript
extends Node2D

var pause_menu : Node = null

func _ready() -> void:
    pause_menu = load("res://Scenes/PauseMenu.tscn").instantiate()
    pause_menu.visible = false
    get_tree().root.add_child(pause_menu)
    pause_menu.connect("gui_input", self, "_on_pause_menu_input")

func _on_pause_menu_input(event: InputEvent) -> void:
    if event.is_action_pressed("ui_accept"):
        get_tree().paused = !get_tree().paused
        pause_menu.visible = !pause_menu.visible
```

### Entity Bat (Fledermaus)
```gdscript
extends CharacterBody2D

const SPEED = 140.0
const DETECTION_RADIUS = 300.0
const ATTACK_RANGE = 50.0
const ATTACK_COOLDOWN = 1.5
const MIN_DISTANCE = 40.0
const SPAWN_RADIUS = 30.0
const RESPAWN_COOLDOWN = 5.0

var is_dead := false
var health := 50
var attack_timer := 0.0
var original_position: Vector2

@export var player: CharacterBody2D
@onready var animation_player = $Sprite2D/AnimationPlayer
@onready var navigation_agent = $NavigationAgent2D

func _ready() -> void:
    randomize()
    add_to_group("enemies")
    original_position = global_position

func _physics_process(delta: float) -> void:
    if is_dead:
        return
    if player:
        var distance_to_player = global_position.distance_to(player.global_position)
        if distance_to_player <= DETECTION_RADIUS:
            navigation_agent.target_position = player.global_position
            var direction = to_local(navigation_agent.get_next_path_position()).normalized()
            if distance_to_player > MIN_DISTANCE:
                velocity = direction * SPEED
            else:
                velocity = Vector2.ZERO

            attack_timer -= delta
            if distance_to_player <= ATTACK_RANGE and attack_timer <= 0.0:
                attack()
        else:
            velocity = Vector2.ZERO
    move_and_slide()
    set_animation()

func attack() -> void:
    if player and not is_dead:
        animation_player.play("attack")
        attack_timer = ATTACK_COOLDOWN
        animation_player.connect("animation_finished", Callable(self, "_on_attack_animation_finished"))

func _on_attack_animation_finished(anim_name: String) -> void:
    if anim_name == "attack" and player:
        var distance_to_player = global_position.distance_to(player.global_position)
        if distance_to_player <= ATTACK_RANGE:
            var random_damage = int(randf_range(7.0, 17.0))
            player.take_damage(random_damage)
    animation_player.disconnect("animation_finished", Callable(self, "_on_attack_animation_finished"))

func set_animation() -> void:
    if is_dead:
        return
    if velocity.x != 0:
        $Sprite2D.scale.x = -1 if velocity.x < 0 else 1
    if is_attacking:
        animation_player.play("attack")
    elif velocity.length() > 0:
        animation_player.play("flying")
    else:
        animation_player.play("idle")

func take_damage(amount: int) -> void:
    if is_dead:
        return
    health -= amount
    if health <= 0:
        die()

func die():
    is_dead = true
    animation_player.play("death")
    velocity = Vector2.ZERO
    queue_free()

    await get_tree().create_timer(1.0).timeout
    await get_tree().create_timer(RESPAWN_COOLDOWN).timeout
    spawn_near_original_position()

func spawn_near_original_position() -> void:
    var random_offset = Vector2(randf_range(-SPAWN_RADIUS, SPAWN_RADIUS), randf_range(-SPAWN_RADIUS, SPAWN_RADIUS))
    global_position = original_position + random_offset
    navigation_agent.target_position = global_position
    print("Fledermaus wieder gespawnt in der Nähe der ursprünglichen Position: ", global_position)
    show()
    is_dead = false
    health = 50
```