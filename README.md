
<!DOCTYPE html>
<html lang="sk">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>PROJECT CHRONICLES</title>

<style>
* {
    box-sizing: border-box;
}

body {
    margin: 0;
    padding: 18px;
    background: #171717;
    color: #e8dfcc;
    font-family: Georgia, serif;
}

.container {
    max-width: 650px;
    margin: auto;
}

h1 {
    text-align: center;
    color: #c49a52;
    letter-spacing: 2px;
}

h2 {
    color: #c49a52;
    border-bottom: 1px solid #66502e;
    padding-bottom: 8px;
}

.panel {
    background: #252525;
    border: 1px solid #51432e;
    border-radius: 8px;
    padding: 15px;
    margin: 15px 0;
}

button {
    background: #72552e;
    color: white;
    border: 1px solid #a17b42;
    border-radius: 5px;
    padding: 12px;
    margin: 4px;
    cursor: pointer;
    font-size: 15px;
}

button:hover {
    background: #96713c;
}

input {
    width: 100%;
    padding: 12px;
    margin: 8px 0;
    background: #333;
    color: white;
    border: 1px solid #777;
    border-radius: 5px;
}

.hidden {
    display: none;
}

#story {
    min-height: 120px;
    line-height: 1.6;
    white-space: pre-line;
}

.actions {
    display: flex;
    flex-wrap: wrap;
}
</style>
</head>

<body>
<div class="container">

<h1>PROJECT CHRONICLES</h1>
<p style="text-align:center;">Temný stredoveký svet bez mágie</p>

<div id="startScreen" class="panel">
    <h2>Nová hra</h2>
    <p>Začni svoj vlastný príbeh v otvorenom svete.</p>
    <label for="playerName">Meno postavy:</label>
    <input id="playerName" placeholder="Zadaj meno postavy">
    <button onclick="startGame()">Začať hru</button>
</div>

<div id="gameScreen" class="hidden">

    <div class="panel">
        <h2>Postava</h2>
        <p id="status"></p>
    </div>

    <div class="panel">
        <h2>Príbeh</h2>
        <div id="story"></div>
    </div>

    <div class="panel">
        <h2>Lokácia: <span id="location">Dornwick</span></h2>
        <div class="actions">
            <button onclick="travel('Kasárne')">Kasárne</button>
            <button onclick="travel('Trhovisko')">Trhovisko</button>
            <button onclick="travel('Hostinec')">Hostinec</button>
        </div>
    </div>

    <div class="panel">
        <h2>Čo chceš urobiť?</h2>
        <input id="actionInput" placeholder="Napíš svoju akciu...">
        <button onclick="customAct()">Vykonať akciu</button>
    </div>

</div>
</div>

<script>
let player = {
    name: "",
    day: 1,
    gold: 10,
    location: "Dornwick"
};

function startGame() {
    const name = document.getElementById("playerName").value.trim();

    if (!name) {
        alert("Najprv zadaj meno postavy.");
        return;
    }

    player.name = name;

    document.getElementById("startScreen").classList.add("hidden");
    document.getElementById("gameScreen").classList.remove("hidden");

    updateStatus();

    writeStory(
        "Vitaj v Dornwicku, " + player.name + ".\n\n" +
        "Pred tebou sa rozprestiera rozsiahly stredoveký svet. " +
        "Kráľovstvá vedú vojny, obchodníci cestujú medzi mestami " +
        "a obyčajní ľudia sa snažia prežiť.\n\n" +
        "Tvoj príbeh sa práve začína."
    );
}

function updateStatus() {
    document.getElementById("status").innerHTML =
        "Meno: " + escapeHTML(player.name) +
        "<br>Deň: " + player.day +
        "<br>Zlato: " + player.gold +
        "<br>Lokácia: " + escapeHTML(player.location);
}

function writeStory(text) {
    document.getElementById("story").textContent = text;
}

function travel(place) {
    player.location = place;
    player.day++;

    updateStatus();

    writeStory(
        "Presunul si sa na miesto: " + place + ".\n\n" +
        "Rozhliadaš sa okolo seba. Čo urobíš ďalej?"
    );
}

function customAct() {
    const input = document.getElementById("actionInput");
    const action = input.value.trim();

    if (!action) {
        alert("Najprv napíš, čo chceš urobiť.");
        return;
    }

    player.day++;

    updateStatus();

    writeStory(
        "Tvoja akcia: " + action + "\n\n" +
        "Svet na tvoju akciu zatiaľ čaká. " +
        "Tento prototyp ešte nemá pripojenú umelú inteligenciu " +
        "ani kompletný herný systém."
    );

    input.value = "";
}

function escapeHTML(text) {
    return text.replace(/[&<>"']/g, function(char) {
        return {
            "&": "&amp;",
            "<": "&lt;",
            ">": "&gt;",
            '"': "&quot;",
            "'": "&#039;"
        }[char];
    });
}
</script>

</body>
</html>
