# dimenswurm-abenteuer
Cool pen and paper Game 

<!DOCTYPE html>
<html lang="de">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Legends of DMZ</title>

<style>
* { box-sizing: border-box; }
body {
  margin: 0;
  background: #171923;
  color: #eee5d3;
  font-family: Arial, sans-serif;
}
header {
  background: #292536;
  padding: 22px;
  text-align: center;
  border-bottom: 2px solid #bd914e;
}
h1 { color: #e6bd77; margin: 0; }
.subtitle { color: #b7a995; margin-top: 7px; }
main { max-width: 900px; margin: auto; padding: 15px; }
.card {
  background: #252735;
  border: 1px solid #514638;
  border-radius: 12px;
  padding: 15px;
  margin-bottom: 14px;
}
h2 { color: #e6bd77; margin-top: 0; }
input, button, select, textarea {
  width: 100%;
  padding: 12px;
  margin: 5px 0;
  border-radius: 8px;
  border: 1px solid #62543e;
  background: #191c28;
  color: white;
  font-size: 15px;
}
button {
  background: #896334;
  border: none;
  cursor: pointer;
  font-weight: bold;
}
button:hover { background: #aa8046; }
.grid {
  display: grid;
  grid-template-columns: repeat(auto-fit,minmax(220px,1fr));
  gap: 12px;
}
.item {
  background: #191c28;
  border-radius: 8px;
  padding: 10px;
  margin: 7px 0;
}
.small { color: #b8ad9c; font-size: 13px; }
#game { display: none; }
#feed { max-height: 250px; overflow-y: auto; }
</style>
</head>

<body>
<header>
  <h1>LEGENDS OF DMZ</h1>
  <div class="subtitle">Dein Abenteuer beginnt hier</div>
</header>

<main>

<section id="start" class="card">
  <h2>Dein Spiel betreten</h2>
  <input id="playerName" placeholder="Dein Spielername">
  <input id="roomCode" placeholder="Gruppencode">
  <button onclick="createRoom()">Neue Welt erstellen</button>
  <button onclick="joinRoom()">Welt betreten</button>
  <p class="small">
    Erstelle eine Welt und teile den Gruppencode mit deinen Freunden.
  </p>
  <p id="status"></p>
</section>

<section id="game">
  <div class="card">
    <h2 id="worldTitle">Deine Welt</h2>
    <p>Gruppencode: <strong id="shownCode"></strong></p>
    <p class="small" id="playerInfo"></p>
  </div>

  <div class="grid">
    <section class="card">
      <h2>Charakter</h2>
      <input id="characterName" placeholder="Charaktername">
      <input id="strength" type="number" placeholder="Stärke">
      <input id="dexterity" type="number" placeholder="Geschicklichkeit">
      <input id="hp" type="number" placeholder="Lebenspunkte">
      <button onclick="saveCharacter()">Charakter speichern</button>
      <div id="characters"></div>
    </section>

    <section class="card">
      <h2>DMZ & Inventar</h2>
      <input id="money" type="number" placeholder="DMZ-Bestand">
      <button onclick="saveMoney()">DMZ speichern</button>
      <input id="itemName" placeholder="Gegenstand">
      <input id="itemAmount" type="number" placeholder="Anzahl">
      <button onclick="addItem()">Gegenstand hinzufügen</button>
      <div id="inventory"></div>
    </section>

    <section class="card">
      <h2>Bosse & Gegner</h2>
      <input id="bossName" placeholder="Name des Gegners">
      <input id="bossHP" type="number" placeholder="Lebenspunkte">
      <button onclick="addBoss()">Gegner erstellen</button>
      <div id="bosses"></div>
    </section>

    <section class="card">
      <h2>Würfel</h2>
      <select id="dice">
        <option value="4">W4</option>
        <option value="6">W6</option>
        <option value="10">W10</option>
        <option value="20" selected>W20</option>
        <option value="100">W100</option>
      </select>
      <button onclick="rollDice()">Würfeln</button>
      <h2 id="diceResult">–</h2>
    </section>

    <section class="card">
      <h2>Runenwerkstatt</h2>
      <textarea id="runeText" placeholder="Beschreibe deine Rune oder ihre Linien..."></textarea>
      <button onclick="addRune()">Rune eintragen</button>
      <div id="runes"></div>
    </section>

    <section class="card">
      <h2>Abenteuer & Ereignisse</h2>
      <textarea id="eventText" placeholder="Was passiert in der Welt?"></textarea>
      <button onclick="addEvent()">Ereignis veröffentlichen</button>
      <div id="feed"></div>
    </section>
  </div>
</section>

</main>

<!-- Firebase: Online-Speicherung und gemeinsame Spielwelt -->
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-app-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-auth-compat.js"></script>
<script src="https://www.gstatic.com/firebasejs/10.12.2/firebase-database-compat.js"></script>

<script>
// HIER DEINE FIREBASE-DATEN EINTRAGEN
const firebaseConfig = {
  apiKey: "DEIN_API_KEY",
  authDomain: "DEIN_PROJEKT.firebaseapp.com",
  databaseURL: "DEINE_DATABASE_URL",
  projectId: "DEIN_PROJEKT",
  appId: "DEINE_APP_ID"
};

firebase.initializeApp(firebaseConfig);
const auth = firebase.auth();
const db = firebase.database();

let room = "";
let player = "";
let game = null;

function getCode() {
  return Math.random().toString(36).substring(2, 10).toUpperCase();
}

async function createRoom() {
  player = document.getElementById("playerName").value.trim();
  if (!player) return alert("Bitte Spielernamen eingeben.");

  try {
    await auth.signInAnonymously();
    room = getCode();

    await db.ref("rooms/" + room).set({
      createdBy: player,
      characters: {},
      inventory: {},
      bosses: {},
      runes: {},
      events: {}
    });

    enterGame();
  } catch (e) {
    alert("Fehler: " + e.message);
  }
}

async function joinRoom() {
  player = document.getElementById("playerName").value.trim();
  room = document.getElementById("roomCode").value.trim().toUpperCase();

  if (!player || !room) return alert("Name und Gruppencode eingeben.");

  try {
    await auth.signInAnonymously();
    const snapshot = await db.ref("rooms/" + room).get();

    if (!snapshot.exists()) return alert("Welt nicht gefunden.");

    enterGame();
  } catch (e) {
    alert("Fehler: " + e.message);
  }
}

function enterGame() {
  document.getElementById("start").style.display = "none";
  document.getElementById("game").style.display = "block";
  document.getElementById("shownCode").textContent = room;
  document.getElementById("playerInfo").textContent = "Spieler: " + player;

  game = db.ref("rooms/" + room);
  game.on("value", snapshot => {
    const data = snapshot.val();
    if (!data) return;
    showList("characters", data.characters, "Charaktere");
    showList("inventory", data.inventory, "Inventar");
    showList("bosses", data.bosses, "Gegner");
    showList("runes", data.runes, "Runen");
    showList("feed", data.events, "Ereignisse");
  });
}

function showList(element, data, heading) {
  const box = document.getElementById(element);
  box.innerHTML = "";
  if (!data) return;

  Object.entries(data).forEach(([id, value]) => {
    const div = document.createElement("div");
    div.className = "item";
    const title = document.createElement("strong");
    title.textContent = value.name || value.text || heading;
    const detail = document.createElement("p");
    detail.textContent = value.details || "";
    div.append(title, detail);

    if (element === "bosses") {
      const damage = document.createElement("button");
      damage.textContent = "10 Schaden";
      damage.onclick = () => game.child("bosses/" + id + "/hp")
        .transaction(hp => Math.max(0, (Number(hp) || 0) - 10));
      div.append(damage);
    }

    box.append(div);
  });
}

function saveCharacter() {
  const name = document.getElementById("characterName").value.trim();
  if (!name) return alert("Charaktername fehlt.");

  game.child("characters").push({
    name,
    details: "Stärke: " + document.getElementById("strength").value +
      " | Geschick: " + document.getElementById("dexterity").value +
      " | HP: " + document.getElementById("hp").value,
    owner: player
  });
}

function saveMoney() {
  const money = Number(document.getElementById("money").value);
  if (!Number.isFinite(money)) return;
  game.child("players/" + auth.currentUser.uid + "/dmz").set(money);
}

function addItem() {
  const name = document.getElementById("itemName").value.trim();
  const amount = Number(document.getElementById("itemAmount").value);
  if (!name || amount <= 0) return alert("Gegenstand und Anzahl eingeben.");

  game.child("inventory").push({
    name,
    details: "Anzahl: " + amount
  });
}

function addBoss() {
  const name = document.getElementById("bossName").value.trim();
  const hp = Number(document.getElementById("bossHP").value);
  if (!name || hp <= 0) return alert("Name und Lebenspunkte eingeben.");

  game.child("bosses").push({ name, hp, details: "HP: " + hp });
}

function rollDice() {
  const sides = Number(document.getElementById("dice").value);
  const result = Math.floor(Math.random() * sides) + 1;
  document.getElementById("diceResult").textContent =
    "Ergebnis: " + result;
  game.child("events").push({
    text: player + " würfelt W" + sides + ": " + result
  });
}

function addRune() {
  const text = document.getElementById("runeText").value.trim();
  if (!text) return;
  game.child("runes").push({ name: "Rune", details: text });
}

function addEvent() {
  const text = document.getElementById("eventText").value.trim();
  if (!text) return;
  game.child("events").push({ text: player + ": " + text });
}
</script>
</body>
</html>
