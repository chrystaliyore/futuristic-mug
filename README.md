**<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Futuristic 3D Thermo Mug</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            background: linear-gradient(135deg, #0a0a0a 0%, #1a1a2e 50%, #16213e 100%);
            overflow: hidden;
            font-family: 'Arial', sans-serif;
        }
        
        #container {
            width: 100vw;
            height: 100vh;
            position: relative;
        }
        
        #controls {
            position: absolute;
            top: 20px;
            left: 20px;
            z-index: 100;
            color: #00ffff;
            font-size: 14px;
            background: rgba(0, 0, 0, 0.3);
            padding: 15px;
            border-radius: 10px;
            backdrop-filter: blur(10px);
            border: 1px solid rgba(0, 255, 255, 0.2);
        }
        
        #controls button {
            background: linear-gradient(45deg, #00ffff, #8b00ff);
            border: none;
            color: white;
            padding: 8px 12px;
            margin: 5px 0;
            border-radius: 5px;
            cursor: pointer;
            font-size: 12px;
            transition: all 0.3s ease;
        }
        
        #controls button:hover {
            transform: scale(1.05);
            box-shadow: 0 0 20px rgba(0, 255, 255, 0.5);
        }

        #loading {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            color: #00ffff;
            font-size: 18px;
            z-index: 50;
        }

        #message {
            position: absolute;
            bottom: 30px;
            left: 50%;
            transform: translateX(-50%);
            z-index: 100;
            color: #00ffff;
            font-size: 20px;
            font-weight: bold;
            text-align: center;
            background: rgba(0, 0, 0, 0.4);
            padding: 20px 30px;
            border-radius: 15px;
            backdrop-filter: blur(15px);
            border: 2px solid rgba(0, 255, 255, 0.3);
            box-shadow: 0 0 30px rgba(0, 255, 255, 0.2);
            max-width: 90%;
            animation: glow 2s ease-in-out infinite alternate;
        }

        @keyframes glow {
            from {
                box-shadow: 0 0 30px rgba(0, 255, 255, 0.2);
                border-color: rgba(0, 255, 255, 0.3);
            }
            to {
                box-shadow: 0 0 40px rgba(0, 255, 255, 0.4);
                border-color: rgba(0, 255, 255, 0.5);
            }
        }
    </style>
</head>
<body>
    <div id="container">
        <div id="loading">Loading 3D Scene...</div>
        <div id="controls" style="display: none;">
            <div>🎮 Controls</div>
            <button onclick="toggleAnimation()">Toggle Float</button>
            <button onclick="toggleLighting()">Toggle Lighting</button>
            <button onclick="resetCamera()">Reset View</button>
        </div>
        <div id="message">
            🤖 Mug Dispatch Confirmed! Thanks — my circuits are buzzing. Your mug will be shipped soon.
        </div>
    </div>

    <script type="importmap">
    {
        "imports": {
            "three": "https://unpkg.com/three@0.156.1/build/three.module.js"
        }
    }
    </script>

    <script type="module">
        import * as THREE from 'three';

        let scene, camera, renderer, mug, rimLight, ambientLight;
        let animationEnabled = true;
        let lightingEnabled = true;
        let mouseX = 0, mouseY = 0;
        
        // Make functions global for button onclick
        window.toggleAnimation = () => { animationEnabled = !animationEnabled; };
        window.toggleLighting = () => { lightingEnabled = !lightingEnabled; };
        window.resetCamera = () => { camera.position.set(0, 2, 8); camera.lookAt(0, 0, 0); };
        
        function init() {
            // Hide loading, show controls
            document.getElementById('loading').style.display = 'none';
            document.getElementById('controls').style.display = 'block';
            
            // Scene setup
            scene = new THREE.Scene();
            scene.fog = new THREE.Fog(0x000011, 10, 50);
            
            // Camera
            camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 1000);
            camera.position.set(0, 2, 8);
            camera.lookAt(0, 0, 0);
            
            // Renderer
            renderer = new THREE.WebGLRenderer({ antialias: true, alpha: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setClearColor(0x000000, 0);
            renderer.shadowMap.enabled = true;
            renderer.shadowMap.type = THREE.PCFSoftShadowMap;
            renderer.toneMapping = THREE.ACESFilmicToneMapping;
            renderer.toneMappingExposure = 1.2;
            document.getElementById('container').appendChild(renderer.domElement);
            
            createMug();
            setupLighting();
            setupParticles();
            
            // Mouse interaction
            document.addEventListener('mousemove', onMouseMove);
            window.addEventListener('resize', onWindowResize);
            
            animate();
        }
        
        function createMug() {
            const group = new THREE.Group();
            
            // Main mug body (cylinder)
            const bodyGeometry = new THREE.CylinderGeometry(1.2, 1.4, 3, 32);
            const bodyMaterial = new THREE.MeshPhysicalMaterial({
                color: 0x1a1a1a,
                metalness: 0.8,
                roughness: 0.2,
                clearcoat: 0.8,
                clearcoatRoughness: 0.1,
                reflectivity: 0.9
            });
            const body = new THREE.Mesh(bodyGeometry, bodyMaterial);
            body.castShadow = true;
            body.receiveShadow = true;
            group.add(body);
            
            // Rim (top edge)
            const rimGeometry = new THREE.CylinderGeometry(1.25, 1.25, 0.1, 32);
            const rimMaterial = new THREE.MeshPhysicalMaterial({
                color: 0x333333,
                metalness: 0.9,
                roughness: 0.1,
                emissive: 0x001122,
                emissiveIntensity: 0.3
            });
            const rim = new THREE.Mesh(rimGeometry, rimMaterial);
            rim.position.y = 1.55;
            group.add(rim);
            
            // Lid
            const lidGeometry = new THREE.CylinderGeometry(1.1, 1.1, 0.2, 32);
            const lidMaterial = new THREE.MeshPhysicalMaterial({
                color: 0x2a2a2a,
                metalness: 0.7,
                roughness: 0.3
            });
            const lid = new THREE.Mesh(lidGeometry, lidMaterial);
            lid.position.y = 1.7;
            group.add(lid);
            
            // Holographic rim light effect
            const rimLightGeometry = new THREE.RingGeometry(1.3, 1.4, 32);
            const rimLightMaterial = new THREE.MeshBasicMaterial({
                color: 0x00ffff,
                transparent: true,
                opacity: 0.6,
                side: THREE.DoubleSide
            });
            rimLight = new THREE.Mesh(rimLightGeometry, rimLightMaterial);
            rimLight.position.y = 1.55;
            rimLight.rotation.x = Math.PI / 2;
            group.add(rimLight);
            
            // Add OPEN VALUE logo
            const canvas = document.createElement('canvas');
            const context = canvas.getContext('2d');
            canvas.width = 512;
            canvas.height = 256;
            
            // Create gradient background for logo
            const gradient = context.createLinearGradient(0, 0, 512, 0);
            gradient.addColorStop(0, 'rgba(0, 255, 255, 0.1)');
            gradient.addColorStop(0.5, 'rgba(139, 0, 255, 0.1)');
            gradient.addColorStop(1, 'rgba(0, 255, 255, 0.1)');
            context.fillStyle = gradient;
            context.fillRect(0, 0, 512, 256);
            
            // Draw OPEN VALUE text
            context.fillStyle = '#ffffff';
            context.font = 'bold 48px Arial, sans-serif';
            context.textAlign = 'center';
            context.textBaseline = 'middle';
            
            // Add glow effect
            context.shadowColor = '#00ffff';
            context.shadowBlur = 20;
            context.fillText('OPEN', 256, 100);
            context.fillText('VALUE', 256, 160);
            
            // Create texture from canvas
            const logoTexture = new THREE.CanvasTexture(canvas);
            logoTexture.needsUpdate = true;
            
            const logoGeometry = new THREE.PlaneGeometry(1.6, 0.8);
            const logoMaterial = new THREE.MeshPhysicalMaterial({
                map: logoTexture,
                transparent: true,
                opacity: 0.9,
                emissive: 0x002244,
                emissiveIntensity: 0.3,
                metalness: 0.1,
                roughness: 0.8
            });
            const logo = new THREE.Mesh(logoGeometry, logoMaterial);
            logo.position.set(0, 0, 1.42);
            group.add(logo);
            
            mug = group;
            scene.add(mug);
        }
        
        function setupLighting() {
            // Ambient light
            ambientLight = new THREE.AmbientLight(0x404040, 0.3);
            scene.add(ambientLight);
            
            // Key light (studio lighting)
            const keyLight = new THREE.DirectionalLight(0xffffff, 1.2);
            keyLight.position.set(5, 8, 5);
            keyLight.castShadow = true;
            keyLight.shadow.mapSize.width = 2048;
            keyLight.shadow.mapSize.height = 2048;
            keyLight.shadow.camera.near = 0.5;
            keyLight.shadow.camera.far = 50;
            scene.add(keyLight);
            
            // Fill light
            const fillLight = new THREE.DirectionalLight(0x4488ff, 0.4);
            fillLight.position.set(-3, 4, -2);
            scene.add(fillLight);
            
            // Rim light (neon effect)
            const neonLight1 = new THREE.PointLight(0x00ffff, 2, 10);
            neonLight1.position.set(3, 2, 3);
            scene.add(neonLight1);
            
            const neonLight2 = new THREE.PointLight(0x8b00ff, 1.5, 10);
            neonLight2.position.set(-3, 2, 3);
            scene.add(neonLight2);
            
            // Background accent light
            const accentLight = new THREE.PointLight(0x0066ff, 0.8, 20);
            accentLight.position.set(0, -5, -10);
            scene.add(accentLight);
        }
        
        function setupParticles() {
            const particleGeometry = new THREE.BufferGeometry();
            const particleCount = 200;
            const positions = new Float32Array(particleCount * 3);
            
            for (let i = 0; i < particleCount * 3; i++) {
                positions[i] = (Math.random() - 0.5) * 50;
            }
            
            particleGeometry.setAttribute('position', new THREE.BufferAttribute(positions, 3));
            
            const particleMaterial = new THREE.PointsMaterial({
                color: 0x00ffff,
                size: 0.1,
                transparent: true,
                opacity: 0.3,
                blending: THREE.AdditiveBlending
            });
            
            const particles = new THREE.Points(particleGeometry, particleMaterial);
            scene.add(particles);
        }
        
        function animate() {
            requestAnimationFrame(animate);
            
            const time = Date.now() * 0.001;
            
            if (animationEnabled && mug) {
                // Floating animation
                mug.position.y = Math.sin(time * 0.8) * 0.3;
                mug.rotation.y = time * 0.2;
                
                // Subtle tilt based on mouse
                mug.rotation.x = mouseY * 0.1;
                mug.rotation.z = mouseX * 0.05;
            }
            
            if (lightingEnabled && rimLight) {
                // Animated rim light color
                const hue = (time * 0.5) % 1;
                rimLight.material.color.setHSL(hue, 1, 0.5);
                rimLight.material.opacity = 0.4 + Math.sin(time * 2) * 0.2;
            }
            
            // Camera slight movement
            camera.position.x += (mouseX * 2 - camera.position.x) * 0.02;
            camera.position.y += (-mouseY * 2 + 2 - camera.position.y) * 0.02;
            camera.lookAt(scene.position);
            
            renderer.render(scene, camera);
        }
        
        function onMouseMove(event) {
            mouseX = (event.clientX / window.innerWidth) * 2 - 1;
            mouseY = -(event.clientY / window.innerHeight) * 2 + 1;
        }
        
        function onWindowResize() {
            camera.aspect = window.innerWidth / window.innerHeight;
            camera.updateProjectionMatrix();
            renderer.setSize(window.innerWidth, window.innerHeight);
        }
        
        // Initialize the scene when the page loads
        window.addEventListener('load', init);
    </script>
</body>
</html>**
