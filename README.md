
Mask Tiger <therealmasktiger@gmail.com>
Mon, Jun 22, 8:23 PM (16 hours ago)
to me

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Subway Split-Back Runner 3D - Standard Production Edition</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            background-color: #030308;
            font-family: 'SF Pro Display', -apple-system, system-ui, sans-serif;
            color: #fff;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            min-height: 100vh;
            overflow: hidden;
        }
        #gameWrapper {
            position: relative;
            width: 800px;
            height: 600px;
            background-color: #000;
            border-radius: 20px;
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.8), 0 0 40px rgba(139, 92, 246, 0.15);
            border: 1px solid rgba(255, 255, 255, 0.05);
            overflow: hidden;
        }
        canvas {
            display: block;
        }
        #hud {
            position: absolute;
            top: 24px;
            left: 24px;
            right: 24px;
            display: flex;
            justify-content: space-between;
            pointer-events: none;
            z-index: 5;
            font-family: monospace;
        }
        .metric-box {
            background: rgba(10, 10, 18, 0.7);
            backdrop-filter: blur(16px);
            padding: 10px 20px;
            border-radius: 12px;
            border: 1px solid rgba(255, 255, 255, 0.08);
        }
        .metric-label {
            font-size: 10px;
            color: #71717a;
            text-transform: uppercase;
            letter-spacing: 1.5px;
            margin-bottom: 2px;
        }
        .metric-value {
            font-size: 22px;
            font-weight: bold;
            color: #a78bfa;
        }
        .ui-screen {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            background: rgba(4, 4, 8, 0.9);
            backdrop-filter: blur(12px);
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            z-index: 10;
        }
        .hidden { display: none !important; }
        h1 {
            font-size: 42px;
            font-weight: 900;
            letter-spacing: 2px;
            margin-bottom: 6px;
            background: linear-gradient(135deg, #fff 0%, #a78bfa 100%);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }
        .desc {
            color: #64748b;
            font-size: 14px;
            margin-bottom: 35px;
            letter-spacing: 1px;
        }
        .btn-action {
            background: linear-gradient(135deg, #6d28d9 0%, #4c1d95 100%);
            color: #fff;
            border: 1px solid rgba(255, 255, 255, 0.1);
            padding: 16px 40px;
            font-size: 16px;
            font-weight: bold;
            border-radius: 30px;
            cursor: pointer;
            box-shadow: 0 8px 25px rgba(109, 40, 217, 0.3);
            transition: all 0.2s ease;
        }
        .btn-action:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 30px rgba(109, 40, 217, 0.4);
            filter: brightness(1.1);
        }
    </style>
</head>
<body>

    <div id="gameWrapper">
        <div id="hud">
            <div class="metric-box">
                <div class="metric-label">Score</div>
                <div id="scoreVal" class="metric-value">00000</div>
            </div>
            <div class="metric-box" style="text-align: center;">
                <div class="metric-label">High Score</div>
                <div id="highScoreVal" class="metric-value">00000</div>
            </div>
            <div class="metric-box">
                <div class="metric-label">Coins</div>
                <div id="coinsVal" class="metric-value">000</div>
            </div>
        </div>

        <canvas id="gameCanvas" width="800" height="600"></canvas>

        <div id="menuScreen" class="ui-screen">
            <h1>SPLIT PANEL RUNNER</h1>
            <div class="desc">High-Contrast Urban Cyber Environment</div>
            <button class="btn-action" onclick="launchGame()">START RUN</button>
        </div>

        <div id="crashScreen" class="ui-screen hidden">
            <h1 style="background: linear-gradient(135deg, #ef4444 0%, #b91c1c 100%); -webkit-background-clip: text; -webkit-text-fill-color: transparent;">CRASH DETECTED</h1>
            <div id="summaryText" class="desc">Distance achieved: 0m</div>
            <button class="btn-action" style="background: linear-gradient(135deg, #dc2626 0%, #991b1b 100%); box-shadow: 0 8px 20px rgba(220, 38, 38, 0.3);" onclick="launchGame()">REINITIALIZE LOOP</button>
        </div>
    </div>

    <script>
        const canvas = document.getElementById("gameCanvas");
        const ctx = canvas.getContext("2d");
        
        const menuScreen = document.getElementById("menuScreen");
        const crashScreen = document.getElementById("crashScreen");
        const summaryText = document.getElementById("summaryText");
        const scoreVal = document.getElementById("scoreVal");
        const coinsVal = document.getElementById("coinsVal");
        const highScoreVal = document.getElementById("highScoreVal");

        // --- GLOBAL DESIGN CONSTANTS ---
        const CONFIG = {
            focus: 300,
            horizonY: 240,
            runwayLength: 550,
            laneSpacing3D: 75,
            lanesX: [-75, 0, 75],
            playerZ: 35
        };

        // --- SYSTEM ENGINE VARIABLES ---
        let runActive = false;
        let elapsedDistance = 0;
        let gatheredCoins = 0;
        let runningSpeed = 0;
        let currentLane = 1;
        let lastTime = 0;
        let groundTextureOffset = 0;
        let screenShakeTime = 0;

        let mapObstacles = [];
        let mapDecorations = [];
        let particles = [];
        let spawnAccumulator = 0;

        let player = {
            currentX: 0,
            targetX: 0,
            y3d: 0,
            vY: 0,
            isJumping: false,
            isSliding: false,
            slideTimer: 0,
            w: 40,
            h: 76,
            flapAngleL: 0,
            flapAngleR: 0,
            swingForce: 0
        };

        // Local Storage HighScore Memory Hydration
        let storedHighScore = localStorage.getItem("split_runner_highscore") || 0;
        highScoreVal.innerText = parseInt(storedHighScore).toString().padStart(5, '0');

        // --- INTERCEPT INPUTS ---
        document.addEventListener("keydown", (e) => {
            if (!runActive) return;
            if (["ArrowUp", "ArrowDown", "ArrowLeft", "ArrowRight", " "].includes(e.key)) {
                e.preventDefault(); // Stop webpage body window scroll shifting
            }
            
            if (e.key === "ArrowLeft" && currentLane > 0) {
                currentLane--;
                player.targetX = CONFIG.lanesX[currentLane];
                player.swingForce = 22;
            }
            if (e.key === "ArrowRight" && currentLane < 2) {
                currentLane++;
                player.targetX = CONFIG.lanesX[currentLane];
                player.swingForce = -22;
            }
            if (e.key === "ArrowUp" && !player.isJumping && !player.isSliding) {
                player.isJumping = true;
                player.vY = 14.5;
            }
            if (e.key === "ArrowDown" && !player.isJumping) {
                player.isSliding = true;
                player.slideTimer = 25; 
            }
        });

        function launchGame() {
            runActive = true;
            elapsedDistance = 0;
            gatheredCoins = 0;
            runningSpeed = 6.5;
            currentLane = 1;
            groundTextureOffset = 0;
            screenShakeTime = 0;
            spawnAccumulator = 0;
            
            player.targetX = CONFIG.lanesX[1];
            player.currentX = CONFIG.lanesX[1];
            player.y3d = 0;
            player.vY = 0;
            player.isJumping = false;
            player.isSliding = false;
            player.slideTimer = 0;
            player.swingForce = 0;

            mapObstacles = [];
            mapDecorations = [];
            particles = [];

            // Setup architectural grid pillars tracking down the perspective road
            for(let z = 60; z < CONFIG.runwayLength; z += 90) {
                mapDecorations.push({ x3d: -160, z3d: z }, { x3d: 160, z3d: z });
            }

            menuScreen.classList.add("hidden");
            crashScreen.classList.add("hidden");
            
            lastTime = performance.now();
            requestAnimationFrame(gameLoop);
        }

        // --- MATH PROJECTION ENGINE ---
        function project3D(x3d, y3d, z3d) {
            let scale = CONFIG.focus / (z3d <= 0 ? 0.01 : z3d);
            let sx = (canvas.width / 2) + x3d * scale;
            let sy = CONFIG.horizonY + (canvas.height - CONFIG.horizonY) * scale - (y3d * scale);
            return { x: sx, y: sy, scale: scale };
        }

        function createCoinBurst(x, y) {
            for(let i=0; i<8; i++) {
                particles.push({
                    x: x, y: y,
                    vx: (Math.random() - 0.5) * 6,
                    vy: (Math.random() - 0.5) * 6 - 2,
                    alpha: 1,
                    size: Math.random() * 3 + 2
                });
            }
        }

        // --- TICK TIME-DELTA UPDATES ---
        function runGamePhysics(dt) {
            elapsedDistance += (runningSpeed * 0.04 * dt);
            scoreVal.innerText = Math.floor(elapsedDistance * 10).toString().padStart(5, '0');
            coinsVal.innerText = gatheredCoins.toString().padStart(3, '0');

            if (runningSpeed < 15) runningSpeed += 0.0015 * dt;

            // Move lines along floor platform relative to speed context
            groundTextureOffset += runningSpeed * 0.5 * dt;

            // Easing lane transitions smoothly
            player.currentX += (player.targetX - player.currentX) * 0.22 * dt;

            if (player.isJumping) {
                player.y3d += player.vY * dt;
                player.vY -= 0.75 * dt; 
                if (player.y3d <= 0) {
                    player.y3d = 0;
                    player.isJumping = false;
                    player.vY = 0;
                }
            }

            if (player.isSliding) {
                player.slideTimer -= dt;
                if (player.slideTimer <= 0) player.isSliding = false;
            }

            // --- SPRING FLAP ENGINE ---
            let runBounce = Math.sin(performance.now() * 0.014) * 4;
            if (player.isJumping) runBounce = -10;
            if (player.isSliding) runBounce = 16;
            player.swingForce *= Math.pow(0.85, dt);

            // Lerp split back cloth geometries
            let targetL = runBounce + (runningSpeed * 0.75) + player.swingForce;
            let targetR = runBounce + (runningSpeed * 0.75) - player.swingForce;
            player.flapAngleL += (targetL - player.flapAngleL) * 0.2 * dt;
            player.flapAngleR += (targetR - player.flapAngleR) * 0.2 * dt;

            // Procedural Decoration Tracking loops
            mapDecorations.forEach(d => {
                d.z3d -= runningSpeed * dt;
                if (d.z3d <= 0) d.z3d = CONFIG.runwayLength;
            });

            // Handle Particles
            for(let i = particles.length-1; i >=0; i--) {
                let p = particles[i];
                p.x += p.vx * dt;
                p.y += p.vy * dt;
                p.alpha -= 0.04 * dt;
                if (p.alpha <= 0) particles.splice(i, 1);
            }

            // Accumulator-based Spawning Loop
            spawnAccumulator += runningSpeed * dt;
            if (spawnAccumulator > 220) {
                spawnAccumulator = 0;
                let pickLane = Math.floor(Math.random() * 3);
                let lx = CONFIG.lanesX[pickLane];
                let roll = Math.random();

                if (roll < 0.35) {
                    mapObstacles.push({ x3d: lx, y3d: 0, z3d: CONFIG.runwayLength, type: 'barrier', w: 48, h: 32 });
                } else if (roll < 0.65) {
                    mapObstacles.push({ x3d: lx, y3d: 0, z3d: CONFIG.runwayLength, type: 'train', w: 56, h: 86 });
                } else {
                    for(let k=0; k<3; k++) {
                        mapObstacles.push({ x3d: lx, y3d: 22, z3d: CONFIG.runwayLength + (k * 40), type: 'coin', w: 14, h: 14 });
                    }
                }
            }

            // High Precision Tracking Collision Checks
            for (let i = mapObstacles.length - 1; i >= 0; i--) {
                let ent = mapObstacles[i];
                ent.z3d -= runningSpeed * dt;

                if (ent.z3d <= 0) {
                    mapObstacles.splice(i, 1);
                    continue;
                }

                // Check depth buffer plane proximity
                if (ent.z3d >= CONFIG.playerZ - 8 && ent.z3d <= CONFIG.playerZ + 8) {
                    // Check horizontal distance map to current player curve position to prevent ghost hits
                    let horizontalDist = Math.abs(ent.x3d - player.currentX);
                    if (horizontalDist < 25) {
                        if (ent.type === 'coin') {
                            gatheredCoins++;
                            let pLoc = project3D(ent.x3d, ent.y3d, ent.z3d);
                            createCoinBurst(pLoc.x, pLoc.y);
                            mapObstacles.splice(i, 1);
                        } else if (ent.type === 'barrier') {
                            if (!(player.isSliding && ent.h <= 35)) {
                                if (player.y3d < ent.h) triggerCrashState();
                            }
                        } else if (ent.type === 'train') {
                            if (player.y3d < ent.h) triggerCrashState();
                        }
                    }
                }
            }
        }

        function triggerCrashState() {
            runActive = false;
            screenShakeTime = 15; // Trigger camera shake
            summaryText.innerText = `Distance achieved: ${Math.floor(elapsedDistance * 10)}m`;
            
            if (Math.floor(elapsedDistance * 10) > storedHighScore) {
                storedHighScore = Math.floor(elapsedDistance * 10);
                localStorage.setItem("split_runner_highscore", storedHighScore);
                highScoreVal.innerText = storedHighScore.toString().padStart(5, '0');
            }

            crashScreen.classList.remove("hidden");
        }

        // --- DRAW RENDERING PIPELINE ---
        function renderScenePipeline() {
            ctx.save();
            if (screenShakeTime > 0) {
                let dx = (Math.random() - 0.5) * 8;
                let dy = (Math.random() - 0.5) * 8;
                ctx.translate(dx, dy);
                screenShakeTime--;
            }

            ctx.fillStyle = "#04040c";
            ctx.fillRect(0, 0, canvas.width, canvas.height);

            // Sky Background
            ctx.fillStyle = "#080710";
            ctx.fillRect(0, 0, canvas.width, CONFIG.horizonY);

            // Neon Horizon
            ctx.strokeStyle = "rgba(139, 92, 246, 0.35)";
            ctx.lineWidth = 2;
            ctx.beginPath(); ctx.moveTo(0, CONFIG.horizonY); ctx.lineTo(canvas.width, CONFIG.horizonY); ctx.stroke();

            // Runway Platform Floor Geometry Mapping
            let pfL = project3D(-160, 0, CONFIG.runwayLength);
            let pfR = project3D(160, 0, CONFIG.runwayLength);
            let pnL = project3D(-180, 0, 20);
            let pnR = project3D(180, 0, 20);

            ctx.fillStyle = "#0a0912";
            ctx.beginPath();
            ctx.moveTo(pnL.x, pnL.y); ctx.lineTo(pfL.x, pfL.y);
            ctx.lineTo(pfR.x, pfR.y); ctx.lineTo(pnR.x, pnR.y);
            ctx.closePath(); ctx.fill();

            // Running Dashed Texture Guideline Steps on Floor
            ctx.strokeStyle = "rgba(255, 255, 255, 0.05)";
            ctx.lineWidth = 2;
            for (let zBase = 20; zBase < CONFIG.runwayLength; zBase += 50) {
                let currentZ = zBase - (groundTextureOffset % 50);
                if (currentZ <= 10) continue;
                let stepL = project3D(-170, 0, currentZ);
                let stepR = project3D(180, 0, currentZ);
                ctx.beginPath(); ctx.moveTo(stepL.x, stepL.y); ctx.lineTo(stepR.x, stepR.y); ctx.stroke();
            }

            // Draw Perspective Lane Border Dividers
            ctx.strokeStyle = "rgba(139, 92, 246, 0.15)";
            [-CONFIG.laneSpacing3D / 2, CONFIG.laneSpacing3D / 2].forEach(lx => {
                let fLine = project3D(lx, 0, CONFIG.runwayLength);
                let nLine = project3D(lx, 0, 20);
                ctx.beginPath(); ctx.moveTo(nLine.x, nLine.y); ctx.lineTo(fLine.x, fLine.y); ctx.stroke();
            });

            // Draw Background Architecture Decor
            mapDecorations.forEach(dec => {
                let p = project3D(dec.x3d, 0, dec.z3d);
                if (p.scale <= 0) return;
                let w = 16 * p.scale;
                let h = 160 * p.scale;
                ctx.fillStyle = "rgba(14, 12, 28, 0.95)";
                ctx.strokeStyle = "rgba(167, 139, 250, 0.12)";
                ctx.fillRect(p.x - w/2, p.y - h, w, h);
                ctx.strokeRect(p.x - w/2, p.y - h, w, h);
            });

            // Draw Road Obstacles/Coins
            mapObstacles.forEach(ent => {
                if (ent.z3d < CONFIG.playerZ - 10) return; // Allow drawing layer to overlay smoothly
                let p = project3D(ent.x3d, ent.y3d, ent.z3d);
                let w = ent.w * p.scale;
                let h = ent.h * p.scale;

                if (ent.type === 'coin') {
                    ctx.fillStyle = "#eab308";
                    ctx.beginPath(); ctx.arc(p.x, p.y - h/2, w/2, 0, Math.PI * 2); ctx.fill();
                } else if (ent.type === 'barrier') {
                    ctx.fillStyle = "#1c1917";
                    ctx.fillRect(p.x - w/2, p.y - h, w, h);
                    ctx.fillStyle = "#dc2626";
                    ctx.fillRect(p.x - w/2, p.y - h, w, h * 0.25);
                } else if (ent.type === 'train') {
                    ctx.fillStyle = "#09090e";
                    ctx.strokeStyle = "rgba(139, 92, 246, 0.4)";
                    ctx.lineWidth = Math.max(1, p.scale * 0.5);
                    ctx.fillRect(p.x - w/2, p.y - h, w, h);
                    ctx.strokeRect(p.x - w/2, p.y - h, w, h);
                }
            });

            // Draw Burst Particles
            particles.forEach(p => {
                ctx.save();
                ctx.globalAlpha = p.alpha;
                ctx.fillStyle = "#f59e0b";
                ctx.fillRect(p.x, p.y, p.size, p.size);
                ctx.restore();
            });

            // --- CHARACTER PROCEDURAL TEXTURE LAYOUT RE-ENGINEERED ---
            let pProj = project3D(player.currentX, player.y3d, CONFIG.playerZ);
            let scale = pProj.scale;
            let cx = pProj.x;
            let cy = pProj.y;

            let vHeight = player.isSliding ? player.h * 0.55 : player.h;
            let pw = player.w * scale;
            let ph = vHeight * scale;

            // Leg steps oscillation mechanics
            ctx.fillStyle = "#1e1b4b";
            let stride = Math.sin(performance.now() * 0.016) * 6 * scale;
            if (player.isJumping || player.isSliding) stride = 0;
            ctx.fillRect(cx - pw * 0.3, cy - ph * 0.25, pw * 0.22, ph * 0.25 + stride);
            ctx.fillRect(cx + pw * 0.08, cy - ph * 0.25, pw * 0.22, ph * 0.25 - stride);

            // Streetwear Hoodie Solid Base Torso
            ctx.fillStyle = "#11101a";
            ctx.fillRect(cx - pw/2, cy - ph, pw, pw * 1.1);

            // --- CRITICAL VISUAL QUIRK: THE CENTER-SPINE SPLIT FISHTAIL HEM ---
            let hemBaseY = cy - ph + (pw * 1.1);
            let tailLen = ph * 0.35;

            // Left Split Panel
            ctx.fillStyle = "#161524";
            ctx.beginPath();
            ctx.moveTo(cx, hemBaseY - 10);
            ctx.lineTo(cx, hemBaseY);
            ctx.lineTo(cx - pw * 0.45 + (player.flapAngleL * 0.45 * scale), hemBaseY + tailLen + (Math.abs(player.flapAngleL) * 0.15 * scale));
            ctx.lineTo(cx - pw * 0.48, hemBaseY + tailLen * 0.5);
            ctx.closePath(); ctx.fill();

            // Right Split Panel
            ctx.fillStyle = "#0c0b14";
            ctx.beginPath();
            ctx.moveTo(cx, hemBaseY - 10);
            ctx.lineTo(cx, hemBaseY);
            ctx.lineTo(cx + pw * 0.1 + (player.flapAngleR * 0.45 * scale), hemBaseY + tailLen + (Math.abs(player.flapAngleR) * 0.15 * scale));
            ctx.lineTo(cx + pw * 0.48, hemBaseY + tailLen * 0.5);
            ctx.closePath(); ctx.fill();

            // Highlight split line indicator
            ctx.strokeStyle = "rgba(139, 92, 246, 0.4)";
            ctx.lineWidth = Math.max(1, scale * 0.8);
            ctx.beginPath(); ctx.moveTo(cx, hemBaseY - 20); ctx.lineTo(cx, hemBaseY); ctx.stroke();

            // Bald Skull Model
            let rad = 11 * scale;
            let hY = cy - ph - rad * 0.4;
            ctx.fillStyle = "#d4a373";
            ctx.beginPath(); ctx.arc(cx, hY, rad, 0, Math.PI * 2); ctx.fill();

            // Volumetric Gradient overlay for head curve
            let bGrad = ctx.createRadialGradient(cx - rad * 0.2, hY - rad * 0.3, rad * 0.2, cx, hY, rad);
            bGrad.addColorStop(0, "rgba(255, 255, 255, 0.15)");
            bGrad.addColorStop(1, "rgba(0, 0, 0, 0.35)");
            ctx.fillStyle = bGrad;
            ctx.beginPath(); ctx.arc(cx, hY, rad, 0, Math.PI * 2); ctx.fill();

            // Oversized Streetwear Outer Hood structure rim
            ctx.fillStyle = "#1c1a2e";
            ctx.beginPath();
            ctx.arc(cx, hY + rad * 0.5, rad * 1.3, Math.PI, 0, true);
            ctx.lineTo(cx + rad * 1.3, hY + rad * 2); ctx.lineTo(cx - rad * 1.3, hY + rad * 2);
            ctx.closePath(); ctx.fill();

            ctx.restore();
        }

        // --- TICK FRAME CONTROLLER ---
        function gameLoop(timestamp) {
            if (!runActive) return;

            // Compute precise frame delta timestamp
            let dt = (timestamp - lastTime) / 16.666; // standard scale normalization to ~60fps target
            lastTime = timestamp;

            // Bound extreme spikes (e.g. backgrounding tab out of view)
            if (dt > 4) dt = 4;

            runGamePhysics(dt);
            renderScenePipeline();

            requestAnimationFrame(gameLoop);
        }

        // Paint basic initialization stage layout
        ctx.fillStyle = "#030308";
        ctx.fillRect(0, 0, canvas.width, canvas.height);
    </script>
</body>
</html>

