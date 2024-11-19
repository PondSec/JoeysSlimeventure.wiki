
# Joey's Slimeventure Wiki

Willkommen im *Joey's Slimeventure* Wiki! Hier findest du alles, was du über die Mechaniken, Gegner, Gegenstände und Welten deines Spiels wissen musst. Diese Seiten sind eine wertvolle Ressource für Spieler, die tiefer in die Abenteuer von Joey eintauchen möchten.

---

## Inhaltsverzeichnis
1. [Spielanleitung](#spielanleitung)
2. [Charaktere](#charaktere)
3. [Gegner und Kreaturen](#gegner-und-kreaturen)
4. [Gegenstände & Upgrades](#gegenstände--upgrades)
5. [Welten und Level](#welten-und-level)
6. [Tipps & Tricks](#tipps--tricks)

---

## 1. Spielanleitung
Hier erfährst du, wie du *Joey's Slimeventure* spielst.

### Steuerung
- **Bewegung**: W, A, S, D oder Pfeiltasten
- **Angriff**: Linke Maustaste
- **Sprung**: Leertaste
- **Spezialfähigkeit**: Rechte Maustaste
- **Inventar öffnen**: I
- **Pause-Menü**: Esc

### Ziel des Spiels
In *Joey's Slimeventure* übernimmst du die Rolle von Joey, einem mutigen Abenteurer, der das Königreich von einer Schleim-Invasion befreien muss. Besiege Feinde, sammle mächtige Artefakte und erkunde gefährliche Welten!

### Spielmodi
- **Abenteuer-Modus**: Erkunde verschiedene Level, besiege Feinde und löse Rätsel.
- **Überlebens-Modus**: Kämpfe gegen endlose Wellen von Slimes und halte so lange wie möglich durch.
- **Herausforderungs-Modus**: Schließe besondere Missionen mit einzigartigen Regeln ab.

---

## 2. Charaktere

### Joey
- **Beschreibung**: Joey ist der Hauptcharakter und ein talentierter Abenteurer mit einer Vielzahl von Fähigkeiten.
- **Fähigkeiten**: 
  - Nahkampfangriff
  - Spezialangriff (aufgeladen durch das Sammeln von Energie)
  - Heilung (erfordert Sammeln von Heiltränken)

---

## 3. Gegner und Kreaturen

### Slimes
- **Beschreibung**: Die Hauptgegner im Spiel, die in verschiedenen Varianten auftreten (z.B. Feuer-Slime, Eis-Slime).
- **Verhalten**: Greifen in Gruppen an und können spezielle Fähigkeiten haben, abhängig von ihrem Typ.

### Entity Bat
- **Beschreibung**: Eine fliegende Kreatur, die den Spieler erkennt und angreift.
- **Code-Details**:
  ```gdscript
  extends CharacterBody2D
  const SPEED = 140.0
  # Weitere Details findest du im Abschnitt zum "Entity Bat" in diesem Wiki
  ```

- **Mechaniken**:
  - Patrouilliert die Umgebung und greift an, wenn sie den Spieler entdeckt.
  - Hat eine Gesundheitsanzeige und kann Schaden nehmen.

---

## 4. Gegenstände & Upgrades

### Heiltränke
- **Effekt**: Stellt Joeys Gesundheit wieder her. Kann in Truhen oder nach dem Besiegen von Feinden gefunden werden.

### Waffen-Upgrades
- **Beschreibung**: Erhöhen Joeys Angriffsstärke oder fügen spezielle Effekte hinzu, z.B. Feuer- oder Giftschaden.

### Rüstungen
- **Funktion**: Erhöhen den Verteidigungswert von Joey und reduzieren den erlittenen Schaden.

---

## 5. Welten und Level

### Das Slime-Königreich
- **Beschreibung**: Das Hauptgebiet des Spiels, voller herausfordernder Gegner und versteckter Schätze.
- **Level-Design**: Enthält Hindernisse, Plattform-Rätsel und geheime Bereiche.

### Der Verzauberte Wald
- **Feinde**: Besondere Gegner wie riesige Spinnen und verfluchte Bäume.
- **Umgebungsgefahren**: Giftige Sümpfe und stachelige Pflanzen.

---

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
