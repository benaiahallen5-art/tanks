<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>HEAVY METAL: 2D TANK BASTION</title>
    <style>
        body { margin: 0; background: #0b0e11; overflow: hidden; font-family: 'Courier New', monospace; }
        #ui { position: absolute; top: 20px; left: 20px; color: #00ff41; pointer-events: none; text-shadow: 0 0 5px #00ff41; }
        .stats { font-size: 14px; background: rgba(0,0,0,0.5); padding: 10px; border: 1px solid #00ff41; }
        #health-container { width: 250px; height: 10px; border: 1px solid #00ff41; margin-top: 5px; }
        #health-bar { width: 100%; height: 100%; background: #00ff41; transition: width 0.2s; }
        canvas { display: block; background: #1a1c1e; }
    </style>
</head>
<body>
    <div id="ui">
        <div class="stats">
            <div>SYSTEM: ONLINE</div>
            <div>HULL INTEGRITY</div>
            <div id="health-container"><div id="health-bar"></div></div>
            <div id="debug">COORDS: 0, 0</div>
            <div id="score">KILLS: 0</div>
        </div>
    </div>
    <canvas id="stage"></canvas>

<script>
/** 
 * --- ENGINE CONFIG & MATH ---
 */
const canvas = document.getElementById('stage');
const ctx = canvas.getContext('2d');
const TILE = 64;
const GRAVITY = 0; // Top-down
const FRICTION = 0.92;
const MAP_SIZE = { x: 30, y: 30 };

let camera = { x: 0, y: 0, shake: 0 };
let keys = {};
let mouse = { x: 0, y: 0, down: false };
let particles = [];
let bullets = [];
let enemies = [];
let score = 0;

// Setup Canvas Size
const resize = () => {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
};
window.onresize = resize; resize();

// Input Listeners
window.onkeydown = e => keys[e.code] = true;
window.onkeyup = e => keys[e.code] = false;
window.onmousemove = e => { mouse.x = e.clientX; mouse.y = e.clientY; };
window.onmousedown = () => mouse.down = true;
window.onmouseup = () => mouse.down = false;

/** 
 * --- WORLD DATA ---
 * 0: Dirt, 1: Steel Wall, 2: Crate
 */
const map = Array.from({length: MAP_SIZE.y}, (v, y) => 
    Array.from({length: MAP_SIZE.x}, (v, x) => {
        if(x === 0 || x === MAP_SIZE.x-1 || y === 0 || y === MAP_SIZE.y-1) return 1;
        return Math.random() > 0.92 ? 1 : 0;
    })
);

/** 
 * --- Vfx & PARTICLES ---
 */
class Particle {
    constructor(x, y, color, size, life) {
        this.x = x; this.y = y;
        this.vx = (Math.random() - 0.5) * 6;
        this.vy = (Math.random() - 0.5) * 6;
        this.life = life;
        this.maxLife = life;
        this.color = color;
        this.size = size;
    }
    update() {
        this.x += this.vx; this.y += this.vy;
        this.life--;
    }
    draw() {
        ctx.globalAlpha = this.life / this.maxLife;
        ctx.fillStyle = this.color;
        ctx.fillRect(this.x - camera.x, this.y - camera.y, this.size, this.size);
        ctx.globalAlpha = 1;
    }
}

const spawnExplosion = (x, y, color, count) => {
    for(let i=0; i<count; i++) particles.push(new Particle(x, y, color, Math.random()*5, 30 + Math.random()*20));
    camera.shake = 10;
};

/** 
 * --- PROJECTILES ---
 */
class Bullet {
    constructor(x, y, angle, speed, damage, owner) {
        this.x = x; this.y = y;
        this.vx = Math.cos(angle) * speed;
        this.vy = Math.sin(angle) * speed;
        this.angle = angle;
        this.damage = damage;
        this.owner = owner;
        this.dead = false;
    }
    update() {
        this.x += this.vx;
        this.y += this.vy;
        
        // Wall Collision
        let tx = Math.floor(this.x / TILE);
        let ty = Math.floor(this.y / TILE);
        if(map[ty] && map[ty][tx] === 1) {
            this.dead = true;
            spawnExplosion(this.x, this.y, '#ffd700', 5);
        }
    }
    draw() {
        ctx.save();
        ctx.translate(this.x - camera.x, this.y - camera.y);
        ctx.rotate(this.angle);
        ctx.fillStyle = '#ff0';
        ctx.fillRect(-6, -2, 12, 4);
        ctx.restore();
    }
}

/** 
 * --- TANK ENTITY ---
 */
class Tank {
    constructor(x, y, color, isPlayer = false) {
        this.x = x; this.y = y;
        this.color = color;
        this.isPlayer = isPlayer;
        this.angle = 0;
        this.turretAngle = 0;
        this.velX = 0; this.velY = 0;
        this.hp = 100;
        this.cooldown = 0;
        this.recoil = 0;
        this.radius = 24;
    }

    update() {
        // Player Control Logic
        if(this.isPlayer) {
            if(keys['KeyW']) {
                this.velX += Math.cos(this.angle) * 0.4;
                this.velY += Math.sin(this.angle) * 0.4;
            }
            if(keys['KeyS']) {
                this.velX -= Math.cos(this.angle) * 0.2;
                this.velY -= Math.sin(this.angle) * 0.2;
            }
            if(keys['KeyA']) this.angle -= 0.05;
            if(keys['KeyD']) this.angle += 0.05;
            
            this.turretAngle = Math.atan2((mouse.y + camera.y) - this.y, (mouse.x + camera.x) - this.x);
            
            if(mouse.down && this.cooldown <= 0) this.shoot();
        } else {
            // Basic Enemy AI
            let dist = Math.hypot(player.x - this.x, player.y - this.y);
            this.turretAngle = Math.atan2(player.y - this.y, player.x - this.x);
            if(dist < 500 && this.cooldown <= 0) this.shoot();
        }

        // Apply Physics
        this.velX *= FRICTION;
        this.velY *= FRICTION;
        
        let nextX = this.x + this.velX;
        let nextY = this.y + this.velY;

        // Tile Collision Check
        if(!this.isColliding(nextX, this.y)) this.x = nextX;
        if(!this.isColliding(this.x, nextY)) this.y = nextY;

        if(this.cooldown > 0) this.cooldown--;
        if(this.recoil > 0) this.recoil *= 0.8;
    }

    isColliding(nx, ny) {
        let tx = Math.floor(nx / TILE);
        let ty = Math.floor(ny / TILE);
        return (map[ty] && map[ty][tx] === 1);
    }

    shoot() {
        bullets.push(new Bullet(
            this.x + Math.cos(this.turretAngle) * 40,
            this.y + Math.sin(this.turretAngle) * 40,
            this.turretAngle, 12, 10, this
        ));
        this.cooldown = 40;
        this.recoil = 15;
        // Muzzle smoke
        for(let i=0; i<3; i++) particles.push(new Particle(this.x + Math.cos(this.turretAngle)*40, this.y + Math.sin(this.turretAngle)*40, '#888', 4, 15));
    }

    draw() {
        ctx.save();
        ctx.translate(this.x - camera.x, this.y - camera.y);
        
        // Shadow
        ctx.fillStyle = 'rgba(0,0,0,0.3)';
        ctx.fillRect(-22, -22, 50, 50);

        // Body
        ctx.rotate(this.angle);
        ctx.fillStyle = '#1a1a1a'; // Treads
        ctx.fillRect(-28, -26, 56, 12);
        ctx.fillRect(-28, 14, 56, 12);
        ctx.fillStyle = this.color;
        ctx.fillRect(-24, -20, 48, 40);
        ctx.restore();

        // Turret
        ctx.save();
        ctx.translate(this.x - camera.x, this.y - camera.y);
        ctx.rotate(this.turretAngle);
        ctx.fillStyle = this.color;
        ctx.fillRect(-10 - this.recoil, -6, 45, 12); // Barrel with recoil
        ctx.beginPath();
        ctx.arc(0, 0, 18, 0, Math.PI*2);
        ctx.fill();
        ctx.strokeStyle = '#000';
        ctx.lineWidth = 2;
        ctx.stroke();
        ctx.restore();
    }
}

/** 
 * --- CORE GAME LOOP ---
 */
const player = new Tank(128, 128, '#4CAF50', true);

const initEnemies = () => {
    for(let i=0; i<5; i++) enemies.push(new Tank(500 + i*300, 500 + i*100, '#f44336'));
};
initEnemies();

function update() {
    player.update();
    
    // Camera follow with shake
    camera.x = player.x - canvas.width/2 + (Math.random() * camera.shake);
    camera.y = player.y - canvas.height/2 + (Math.random() * camera.shake);
    if(camera.shake > 0) camera.shake *= 0.9;

    bullets.forEach((b, i) => {
        b.update();
        // Check Tank Hits
        enemies.concat(player).forEach(t => {
            if(b.owner !== t && Math.hypot(b.x - t.x, b.y - t.y) < t.radius) {
                t.hp -= b.damage;
                b.dead = true;
                spawnExplosion(b.x, b.y, '#f00', 10);
            }
        });
        if(b.dead) bullets.splice(i, 1);
    });

    enemies.forEach((e, i) => {
        e.update();
        if(e.hp <= 0) {
            spawnExplosion(e.x, e.y, '#ff4400', 30);
            enemies.splice(i, 1);
            score += 100;
        }
    });

    particles.forEach((p, i) => {
        p.update();
        if(p.life <= 0) particles.splice(i, 1);
    });

    // UI update
    document.getElementById('health-bar').style.width = player.hp + "%";
    document.getElementById('debug').innerText = `SECTOR: ${Math.floor(player.x/TILE)}, ${Math.floor(player.y/TILE)}`;
    document.getElementById('score').innerText = `KILLS: ${score}`;
}

function render() {
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Draw Floor Tiles
    for(let y=0; y<MAP_SIZE.y; y++) {
        for(let x=0; x<MAP_SIZE.x; x++) {
            if(map[y][x] === 1) {
                ctx.fillStyle = '#454d55';
                ctx.fillRect(x*TILE - camera.x, y*TILE - camera.y, TILE, TILE);
                ctx.strokeStyle = '#343a40';
                ctx.strokeRect(x*TILE - camera.x, y*TILE - camera.y, TILE, TILE);
            }
        }
    }

    particles.forEach(p => p.draw());
    bullets.forEach(b => b.draw());
    enemies.forEach(e => e.draw());
    player.draw();

    requestAnimationFrame(() => {
        update();
        render();
    });
}

render();
</script>
</body>
</html>
