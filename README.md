# Clash-Royale-Mobile
<!DOCTYPE html>
<html>
<head>
    <title>Clash Royale: Minimalist Edition</title>
    <style>
        body { background: #0b2e59; color: white; font-family: 'Arial', sans-serif; text-align: center; user-select: none; margin: 0; padding-bottom: 50px; }
        .stats { background: rgba(0,0,0,0.8); padding: 15px; display: flex; justify-content: space-around; border-bottom: 2px solid #2196f3; position: sticky; top: 0; z-index: 10; }
        #gold { color: #ffd700; font-size: 22px; font-weight: bold; }
        
        .arena { 
            margin: 20px auto; 
            width: 320px; 
            height: 160px; 
            background: #4caf50; 
            border: 5px solid #2e7d32; 
            border-radius: 15px; 
            display: flex; 
            flex-direction: column; 
            align-items: center; 
            justify-content: center; 
            box-shadow: 0 5px 15px rgba(0,0,0,0.5);
            position: relative; 
        }
        #arena-msg { font-size: 28px; font-weight: bold; transition: color 0.2s; }
        
        /* СТИЛЬ ДЛЯ ТЕКСТА ВЫПАДЕНИЯ */
        #chest-log { margin-top: 5px; font-size: 16px; font-weight: bold; min-height: 20px; }
        .log-golden { color: #ffd700; }

        .win-text { color: #00ff88; }
        .lose-text { color: #ff5252; }

        .controls { margin: 20px 0; }
        button { padding: 12px 20px; font-size: 16px; cursor: pointer; border-radius: 10px; border: none; margin: 5px; font-weight: bold; }
        
        .btn-battle { background: #ff5722; color: white; width: 200px; box-shadow: 0 4px #bf360c; }
        .btn-chest { background: #2196f3; color: white; box-shadow: 0 4px #0d47a1; }
        .btn-index { background: #607d8b; color: white; box-shadow: 0 4px #37474f; }
        
        .modal { display: none; position: fixed; z-index: 1000; left: 0; top: 0; width: 100%; height: 100%; background-color: rgba(0,0,0,0.9); }
        .modal-content { background: #1565c0; margin: 2% auto; padding: 20px; border: 3px solid #fff; width: 90%; max-width: 500px; border-radius: 20px; position: relative; }
        .scroll-container { max-height: 450px; overflow-y: auto; display: flex; flex-wrap: wrap; justify-content: center; gap: 10px; padding: 10px; }
        .index-tabs { display: flex; justify-content: center; gap: 10px; margin-bottom: 15px; }
        .tab-btn { background: #0d47a1; color: white; padding: 8px 15px; font-size: 12px; border: 2px solid transparent; border-radius: 5px; cursor: pointer; }
        .tab-btn.active { border-color: #ffd700; background: #1976d2; }
        .card { width: 95px; height: 185px; background: #fff; border-radius: 8px; color: black; padding: 5px; font-size: 11px; border: 3px solid #666; display: flex; flex-direction: column; align-items: center; position: relative; }
        .card img { width: 100%; height: 55px; object-fit: contain; }
        .lvl-badge { position: absolute; top: -8px; right: -8px; background: #e91e63; color: white; padding: 2px 4px; border-radius: 10px; font-size: 10px; border: 2px solid white; font-weight: bold; z-index: 5; }
        .card.golden-style { border-color: #ffd700 !important; box-shadow: 0 0 10px #ffd700; background: linear-gradient(135deg, #fff 0%, #fff9c4 100%); }
        .golden-tag { background: #ffd700; color: #795548; width: 100%; font-weight: bold; font-size: 9px; padding: 2px 0; border-radius: 3px; margin-top: 2px; }
        .pwr { color: #2196f3; font-weight: bold; font-size: 12px; margin-top: auto; }
        .not-owned { opacity: 0.2; filter: grayscale(1); }
        .main-deck { display: flex; flex-wrap: wrap; justify-content: center; gap: 12px; margin-top: 15px; }
    </style>
</head>
<body>

    <div class="stats">
        <div id="gold">💰 0</div>
        <div id="power-stat">⚔️ 0</div>
        <div id="wins">🏆 0</div>
    </div>

    <div class="arena" id="arena-box">
        <div id="arena-msg">ARENA</div>
        <div id="enemy-info" style="font-size: 12px;">Enemy Power: 0</div>
        <div id="chest-log"></div>
    </div>

    <div class="controls">
        <button class="btn-battle" id="battle-btn" onclick="battle()">В БОЙ!</button><br>
        <button class="btn-chest" onclick="openChest()">СУНДУК (50 💰)</button>
        <button class="btn-index" onclick="toggleIndex(true)">ИНДЕКС</button>
    </div>

    <div class="main-deck" id="main-deck-display"></div>

    <div id="index-modal" class="modal">
        <div class="modal-content">
            <span style="position:absolute; right:15px; top:10px; cursor:pointer; font-size:30px;" onclick="toggleIndex(false)">&times;</span>
            <h2 id="index-title" style="margin-bottom: 10px;">INDEX</h2>
            <div class="index-tabs">
                <button id="tab-normal" class="tab-btn active" onclick="setIndexTab('normal')">NORMAL</button>
                <button id="tab-gold" class="tab-btn" style="color:#ffd700" onclick="setIndexTab('gold')">GOLDEN</button>
            </div>
            <div id="index-stats" style="font-size: 14px; margin-bottom: 5px;">Found: 0/19</div>
            <div id="bonus-status" style="font-size: 12px; margin-bottom: 15px; font-weight: bold; border: 1px dashed #ffd700; padding: 8px; min-height: 20px;"></div>
            <div class="scroll-container" id="index-scroll"></div>
        </div>
    </div>

    <script>
        const cardPool = [
            { id: 1, name: "Knight", power: 10, type: "common", img: "https://vignette.wikia.nocookie.net/clashroyale/images/a/ab/KnightCard.png" },
            { id: 2, name: "Archers", power: 10, type: "common", img: "https://vignette.wikia.nocookie.net/clashroyale/images/d/d4/ArchersCard.png" },
            { id: 3, name: "Goblins", power: 8, type: "common", img: "https://vignette.wikia.nocookie.net/clashroyale/images/3/3e/GoblinsCard.png" },
            { id: 13, name: "Skeletons", power: 7, type: "common", img: "https://vignette.wikia.nocookie.net/clashroyale/images/5/53/SkeletonsCard.png" },
            { id: 4, name: "Giant", power: 30, type: "rare", img: "https://vignette.wikia.nocookie.net/clashroyale/images/7/7b/GiantCard.png" },
            { id: 5, name: "Hog Rider", power: 35, type: "rare", img: "https://vignette.wikia.nocookie.net/clashroyale/images/b/b7/HogRiderCard.png" },
            { id: 6, name: "Musketeer", power: 32, type: "rare", img: "https://vignette.wikia.nocookie.net/clashroyale/images/1/1e/MusketeerCard.png" },
            { id: 14, name: "Wizard", power: 40, type: "rare", img: "https://vignette.wikia.nocookie.net/clashroyale/images/a/af/WizardCard.png" },
            { id: 7, name: "Prince", power: 60, type: "epic", img: "https://vignette.wikia.nocookie.net/clashroyale/images/d/d4/PrinceCard.png" },
            { id: 8, name: "Baby Dragon", power: 55, type: "epic", img: "https://vignette.wikia.nocookie.net/clashroyale/images/c/c5/BabyDragonCard.png" },
            { id: 9, name: "Witch", power: 58, type: "epic", img: "https://vignette.wikia.nocookie.net/clashroyale/images/a/a2/WitchCard.png" },
            { id: 15, name: "P.E.K.K.A", power: 85, type: "epic", img: "https://vignette.wikia.nocookie.net/clashroyale/images/b/b5/PEKKACard.png" },
            { id: 17, name: "Executioner", power: 90, type: "epic", img: "https://vignette.wikia.nocookie.net/clashroyale/images/0/0a/ExecutionerCard.png" },
            { id: 10, name: "Mega Knight", power: 120, type: "legendary", img: "https://vignette.wikia.nocookie.net/clashroyale/images/0/0d/MegaKnightCard.png" },
            { id: 11, name: "Sparky", power: 150, type: "legendary", img: "https://vignette.wikia.nocookie.net/clashroyale/images/c/ca/SparkyCard.png" },
            { id: 12, name: "Electro Wizard", power: 130, type: "legendary", img: "https://vignette.wikia.nocookie.net/clashroyale/images/d/d3/ElectroWizardCard.png" },
            { id: 16, name: "The Log", power: 110, type: "legendary", img: "https://vignette.wikia.nocookie.net/clashroyale/images/7/72/TheLogCard.png" },
            { id: 18, name: "Lumberjack", power: 160, type: "legendary", img: "https://vignette.wikia.nocookie.net/clashroyale/images/b/b2/LumberjackCard.png" },
            { id: 19, name: "Princess", power: 145, type: "legendary", img: "https://vignette.wikia.nocookie.net/clashroyale/images/1/12/PrincessCard.png" }
        ];

        const SAVE_KEY = 'clash_royale_final_stable';
        let game = { gold: 200, wins: 0, levels: {}, golden: {}, totalPower: 0, ownedPercent: 0 };
        let currentTab = 'normal';

        function loadGame() {
            const saved = localStorage.getItem(SAVE_KEY);
            if (saved) { game = {...game, ...JSON.parse(saved)}; }
            updateUI();
        }

        function saveGame() { localStorage.setItem(SAVE_KEY, JSON.stringify(game)); }

        function calculatePower(cardId, basePower) {
            let lvl = game.levels[cardId] || 0;
            return lvl === 0 ? 0 : Math.floor(basePower * (1 + (lvl - 1) * 0.15));
        }

        function updateUI() {
            document.getElementById('gold').innerText = `💰 ${game.gold}`;
            document.getElementById('wins').innerText = `🏆 ${game.wins}`;
            let currentPower = 0;
            let ownedCount = 0;
            const deckDiv = document.getElementById('main-deck-display');
            deckDiv.innerHTML = "";
            cardPool.forEach(card => {
                if (game.levels[card.id] > 0) {
                    ownedCount++;
                    currentPower += calculatePower(card.id, card.power);
                    deckDiv.innerHTML += renderCardHTML(card, true);
                }
            });
            game.totalPower = currentPower;
            game.ownedPercent = (ownedCount / cardPool.length) * 100;
            document.getElementById('power-stat').innerText = `⚔️ ${game.totalPower}`;
            document.getElementById('enemy-info').innerText = `Enemy Power: ${15 + (game.wins * 5)}`;
            saveGame(); // АВТОСОХРАНЕНИЕ ТУТ
        }

        function renderCardHTML(card, isOwned, checkGolden = false) {
            const lvl = game.levels[card.id] || 0;
            const isGolden = game.golden[card.id];
            let extraClass = (!isOwned || (checkGolden && !isGolden)) ? "not-owned" : "";
            let pwrDisp = isOwned ? calculatePower(card.id, card.power) : card.power;
            return `<div class="card ${card.type} ${isGolden ? 'golden-style' : ''} ${extraClass}">
                ${isOwned ? `<div class="lvl-badge">lvl ${lvl}</div>` : ''}
                <div class="rarity-label">${card.type.toUpperCase()}</div>
                <img src="${card.img}"><b style="font-size: 10px;">${card.name}</b>
                ${isGolden ? `<div class="golden-tag">✨ GOLDEN</div>` : ''}
                <span class="pwr">⚔️ ${pwrDisp}</span>
            </div>`;
        }

        function battle() {
            let enemy = 15 + (game.wins * 5);
            const btn = document.getElementById('battle-btn');
            const msg = document.getElementById('arena-msg');
            btn.disabled = true;
            msg.className = "";
            msg.innerText = "BATTLE...";

            setTimeout(() => {
                if (game.totalPower >= enemy || Math.random() <= 0.1) {
                    let reward = 100;
                    if (game.ownedPercent >= 75) reward += 25;
                    const goldOwned = cardPool.filter(c => game.golden[c.id]).length;
                    if ((goldOwned / cardPool.length) * 100 >= 75) reward += 25;

                    game.gold += reward;
                    game.wins++;
                    msg.innerText = "VICTORY!";
                    msg.classList.add('win-text');
                } else {
                    msg.innerText = "DEFEAT!";
                    msg.classList.add('lose-text');
                }
                btn.disabled = false;
                updateUI();
            }, 600);
        }

        function openChest() {
            if (game.gold < 50) return;
            game.gold -= 50;
            const roll = Math.random() * 100;
            let rarity = roll <= 3 ? "legendary" : roll <= 13 ? "epic" : roll <= 38 ? "rare" : "common";
            const cards = cardPool.filter(c => c.type === rarity);
            const card = cards[Math.floor(Math.random() * cards.length)];
            
            let isGolden = false;
            if (Math.random() <= 0.35) { game.golden[card.id] = true; game.gold += 20; isGolden = true; }
            game.levels[card.id] = (game.levels[card.id] || 0) + 1;

            // ТЕКСТ ВЫПАДЕНИЯ В АРЕНУ
            const log = document.getElementById('chest-log');
            log.innerText = "Dropped: " + (isGolden ? "✨ " : "") + card.name;
            log.className = isGolden ? "log-golden" : "";

            updateUI();
        }

        function setIndexTab(tab) {
            currentTab = tab;
            document.getElementById('tab-normal').classList.toggle('active', tab === 'normal');
            document.getElementById('tab-gold').classList.toggle('active', tab === 'gold');
            renderIndex();
        }

        function renderIndex() {
            const container = document.getElementById('index-scroll');
            const isGoldTab = currentTab === 'gold';
            const goldOwned = cardPool.filter(c => game.golden[c.id]).length;
            const goldPercent = (goldOwned / cardPool.length) * 100;
            const bonusStatus = document.getElementById('bonus-status');
            
            document.getElementById('index-stats').innerText = isGoldTab ? `Golden: ${goldOwned}/19` : `Found: ${cardPool.filter(c => game.levels[c.id] > 0).length}/19`;
            
            if (isGoldTab) {
                if (goldPercent >= 75) {
                    bonusStatus.innerHTML = "✅ BONUS ACTIVE! You got +25% Gold!";
                    bonusStatus.style.color = "#4caf50";
                } else {
                    bonusStatus.innerHTML = "Collect 75% golden cards, to get +25% Gold bonus";
                    bonusStatus.style.color = "#ffeb3b";
                }
            } else {
                if (game.ownedPercent >= 75) {
                    bonusStatus.innerHTML = "✅ BONUS ACTIVE! You got +25% Gold!";
                    bonusStatus.style.color = "#4caf50";
                } else {
                    bonusStatus.innerHTML = "Collect 75% cards, to get +25% Gold bonus";
                    bonusStatus.style.color = "#ffeb3b";
                }
            }
            container.innerHTML = cardPool.map(c => renderCardHTML(c, game.levels[c.id] > 0, isGoldTab)).join('');
        }

        function toggleIndex(show) {
            document.getElementById('index-modal').style.display = show ? 'block' : 'none';
            if(show) renderIndex();
        }

        loadGame();
    </script>
</body>
</html>
