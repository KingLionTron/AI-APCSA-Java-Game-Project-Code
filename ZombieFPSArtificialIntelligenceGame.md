//Dont copy in preview mode, copy in code tab pls

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.awt.image.BufferedImage;
import java.util.ArrayList;
import java.util.LinkedList;
import java.util.Queue;

public class FpsGame extends JPanel implements ActionListener {
    private int screenWidth;
    private int screenHeight;
    private Timer timer;
    private Robot robot;
    private boolean mouseLocked = true;

    // Dynamic Shipyard Map State
    private int mapWidth = 24;  
    private int mapHeight = 24;
    private int[][] map;
    private int[][] mapHeightData; 

    private int[][] distanceGrid;
    private int[][] escapeNavigationGrid; 
    private int pathUpdateTimer = 0;

    // Player States
    private double playerX;
    private double playerY;
    private double playerAngle; 
    private final double fov = Math.PI / 3.0; 
    private int health;
    private boolean gameOver;
    private boolean gameWon = false;

    // Stamina Tracking Core Engine Modulators
    private double stamina = 100.0;          // Max pool scaled 0 to 100
    private final double maxStamina = 100.0;
    private boolean isExhausted = false;     // Forces complete recovery lock
    private boolean isAttemptingMovement = false; // Tracks if movement keys are pressed across methods

    // Admin Flags
    private boolean isAdminInvincible = false; 
    private boolean isAdminFlying = false;     

    // Speedrun Tracking Clock
    private long runStartTime;
    private long totalElapsedTimeMillis = 0;
    private String finalTimeFormatted = "";

    // Level & Airdrop Timers
    private long levelStartTimeMillis;
    private boolean airdropSpawnedForCurrentLevel = false;
    private int airdropsCollected = 0; // Weapon Progression Tracker

    // Splash Screen Banner Animations
    private int levelSplashFrames = 0;
    private final int maxSplashFrames = 90;

    // Gun Ammo Engine Remodel Core Systems
    private int ammoPistol = 12;
    private int ammoFlintlock = 1;
    private int ammoShotgun = 6;
    private int ammoMachineGun = 30;

    private final int maxPistol = 12;
    private final int maxFlintlock = 1; 
    private final int maxShotgun = 6;
    private final int maxMachineGun = 30;

    private int reservePistol = 36;
    private int reserveFlintlock = 10;
    private int reserveShotgun = 18;
    private int reserveMachineGun = 90;

    private boolean isReloading = false;
    private int reloadProgressFrames = 0;
    private int gunHitFeedbackFrames = 0;

    // Hotbar System (5 Slots)
    private String[] inventory = new String[]{"Pistol", "Empty", "Empty", "Empty", "Empty"};
    private int activeSlot = 0; 
    private boolean isMapExpanded = false; // Toggled via 'Q'

    // Zombie Model
    private class Zombie {
        double x, y;
        boolean alive = true;
        double speed = 0.032;
        int maxHp = 100;
        int currentHp = 100;
        boolean evolved = false;
        double radius = 0.35;
    }
    private ArrayList<Zombie> horde = new ArrayList<>();
    private int currentLevel;

    // Item Pickup Model
    private class Item {
        double x, y;
        boolean active = true;
        boolean isBandaid; // true = Medkit, false = Ammo Box
        boolean isAirdrop = false;
    }
    private ArrayList<Item> pickups = new ArrayList<>();
    private Item targetedFloorItem = null; 

    // Level 10 Escape Core Flags
    private boolean escapeBoatSpawned = false;
    private final double boatX = 1.5;
    private final double boatY = 1.5;

    // Controls/Animation
    public boolean moveForward, moveBackward, strafeLeft, strafeRight, isSprinting, isShooting;
    public int muzzleFlashFrames = 0;
    private int animationTick = 0; 
    private int damageCooldown = 0;
    private int score;

    private double[] depthBuffer;

    public FpsGame() {
        Dimension screenSize = Toolkit.getDefaultToolkit().getScreenSize();
        this.screenWidth = screenSize.width;
        this.screenHeight = screenSize.height;
        
        this.depthBuffer = new double[screenWidth];
        this.setPreferredSize(screenSize);
        this.setBackground(Color.BLACK);

        try {
            robot = new Robot();
        } catch (Exception e) {
            e.printStackTrace();
        }

        Toolkit toolkit = Toolkit.getDefaultToolkit();
        BufferedImage cursorImg = new BufferedImage(1, 1, BufferedImage.TYPE_INT_ARGB);
        Cursor blankCursor = toolkit.createCustomCursor(cursorImg, new Point(0, 0), "blank");
        this.setCursor(blankCursor);

        this.currentLevel = 1;
        this.score = 0;
        initLevelSession(true); 

        setupKeyBindings(); 

        timer = new Timer(16, this);
        timer.start();

        this.addMouseMotionListener(new MouseMotionAdapter() {
            @Override
            public void mouseMoved(MouseEvent e) {
                if (!mouseLocked || gameOver || gameWon) return;
                int centerX = screenWidth / 2;
                int deltaX = e.getXOnScreen() - centerX;
                if (deltaX != 0) {
                    playerAngle += deltaX * 0.0025; 
                    robot.mouseMove(centerX, screenHeight / 2); 
                }
            }
        });

        this.addMouseListener(new MouseAdapter() {
            @Override
            public void mousePressed(MouseEvent e) {
                if (gameOver || gameWon) return;
                
                // LEFT CLICK: Fire Active Weapon
                if (e.getButton() == MouseEvent.BUTTON1) { 
                    String currentGun = inventory[activeSlot];
                    if (currentGun.equals("Empty")) currentGun = "Hands"; 

                    if (isShooting || isReloading) return;

                    if (currentGun.equals("Hands")) {
                        isShooting = true;
                        muzzleFlashFrames = 6;
                        processMeleeHit();
                        return;
                    }

                    boolean structuralHasAmmo = false;
                    if (isAdminInvincible) structuralHasAmmo = true;
                    else if (currentGun.equals("Pistol") && ammoPistol > 0) structuralHasAmmo = true;
                    else if (currentGun.equals("Flintlock") && ammoFlintlock > 0) structuralHasAmmo = true;
                    else if (currentGun.equals("Shotgun") && ammoShotgun > 0) structuralHasAmmo = true;
                    else if (currentGun.equals("Machine Gun") && ammoMachineGun > 0) structuralHasAmmo = true;

                    if (structuralHasAmmo) {
                        isShooting = true;
                        muzzleFlashFrames = currentGun.equals("Machine Gun") ? 4 : 8;
                        if (!isAdminInvincible) {
                            if (currentGun.equals("Pistol")) ammoPistol--;
                            else if (currentGun.equals("Flintlock")) ammoFlintlock--;
                            else if (currentGun.equals("Shotgun")) ammoShotgun--;
                            else if (currentGun.equals("Machine Gun")) ammoMachineGun--;
                        }
                        
                        if (currentGun.equals("Shotgun")) {
                            processShotgunSpread();
                        } else {
                            processSingleBulletRay(currentGun);
                        }
                    }
                } 
                // RIGHT CLICK: Reload Mechanism
                else if (e.getButton() == MouseEvent.BUTTON3) { 
                    triggerReloadSequence();
                }
            }
        });
    }

    private void setupKeyBindings() {
        InputMap im = this.getInputMap(JComponent.WHEN_IN_FOCUSED_WINDOW);
        ActionMap am = this.getActionMap();

        im.put(KeyStroke.getKeyStroke("pressed W"), "pressW");
        im.put(KeyStroke.getKeyStroke("released W"), "releaseW");
        im.put(KeyStroke.getKeyStroke("pressed S"), "pressS");
        im.put(KeyStroke.getKeyStroke("released S"), "releaseS");
        im.put(KeyStroke.getKeyStroke("pressed A"), "pressA");
        im.put(KeyStroke.getKeyStroke("released A"), "releaseA");
        im.put(KeyStroke.getKeyStroke("pressed D"), "pressD");
        im.put(KeyStroke.getKeyStroke("released D"), "releaseD");
        
        // Use explicit virtual keycodes to prevent jGRASP focus / raw event absorption errors
        im.put(KeyStroke.getKeyStroke(KeyEvent.VK_SHIFT, InputEvent.SHIFT_DOWN_MASK, false), "pressShift");
        im.put(KeyStroke.getKeyStroke(KeyEvent.VK_SHIFT, 0, true), "releaseShift");
        
        im.put(KeyStroke.getKeyStroke("pressed 1"), "slot1");
        im.put(KeyStroke.getKeyStroke("pressed 2"), "slot2");
        im.put(KeyStroke.getKeyStroke("pressed 3"), "slot3");
        im.put(KeyStroke.getKeyStroke("pressed 4"), "slot4");
        im.put(KeyStroke.getKeyStroke("pressed 5"), "slot5");

        im.put(KeyStroke.getKeyStroke("pressed Q"), "toggleMap");
        im.put(KeyStroke.getKeyStroke("pressed P"), "toggleInvincibility");
        im.put(KeyStroke.getKeyStroke("pressed H"), "toggleFlight");
        im.put(KeyStroke.getKeyStroke("pressed L"), "skipLevel");
        im.put(KeyStroke.getKeyStroke("pressed R"), "reloadOrRestart");
        im.put(KeyStroke.getKeyStroke("pressed ESCAPE"), "quitGame");

        am.put("pressW", new AbstractAction() { public void actionPerformed(ActionEvent e) { moveForward = true; } });
        am.put("releaseW", new AbstractAction() { public void actionPerformed(ActionEvent e) { moveForward = false; } });
        am.put("pressS", new AbstractAction() { public void actionPerformed(ActionEvent e) { moveBackward = true; } });
        am.put("releaseS", new AbstractAction() { public void actionPerformed(ActionEvent e) { moveBackward = false; } });
        am.put("pressA", new AbstractAction() { public void actionPerformed(ActionEvent e) { strafeLeft = true; } });
        am.put("releaseA", new AbstractAction() { public void actionPerformed(ActionEvent e) { strafeLeft = false; } });
        am.put("pressD", new AbstractAction() { public void actionPerformed(ActionEvent e) { strafeRight = true; } });
        am.put("releaseD", new AbstractAction() { public void actionPerformed(ActionEvent e) { strafeRight = false; } });
        
        am.put("pressShift", new AbstractAction() { public void actionPerformed(ActionEvent e) { isSprinting = true; } });
        am.put("releaseShift", new AbstractAction() { public void actionPerformed(ActionEvent e) { isSprinting = false; } });

        am.put("slot1", new AbstractAction() { public void actionPerformed(ActionEvent e) { activeSlot = 0; isReloading = false; } });
        am.put("slot2", new AbstractAction() { public void actionPerformed(ActionEvent e) { activeSlot = 1; isReloading = false; } });
        am.put("slot3", new AbstractAction() { public void actionPerformed(ActionEvent e) { activeSlot = 2; isReloading = false; } });
        am.put("slot4", new AbstractAction() { public void actionPerformed(ActionEvent e) { activeSlot = 3; isReloading = false; } });
        am.put("slot5", new AbstractAction() { public void actionPerformed(ActionEvent e) { activeSlot = 4; isReloading = false; } });

        am.put("toggleMap", new AbstractAction() { public void actionPerformed(ActionEvent e) { isMapExpanded = !isMapExpanded; } });

        am.put("reloadOrRestart", new AbstractAction() {
            public void actionPerformed(ActionEvent e) {
                if (gameOver || gameWon) {
                    initLevelSession(true);
                } else {
                    triggerReloadSequence();
                }
            }
        });

        am.put("toggleInvincibility", new AbstractAction() { public void actionPerformed(ActionEvent e) { isAdminInvincible = !isAdminInvincible; } });
        am.put("toggleFlight", new AbstractAction() { public void actionPerformed(ActionEvent e) { isAdminFlying = !isAdminFlying; } });
        am.put("skipLevel", new AbstractAction() { public void actionPerformed(ActionEvent e) { forceSkipLevel(); } });
        am.put("quitGame", new AbstractAction() { public void actionPerformed(ActionEvent e) { System.exit(0); } });
    }

    private void triggerReloadSequence() {
        String gun = inventory[activeSlot];
        if (gun.equals("Empty") || gun.equals("Hands") || isReloading || isAdminInvincible) return;

        if (gun.equals("Pistol") && ammoPistol < maxPistol && reservePistol > 0) {
            isReloading = true; reloadProgressFrames = 40;
        } else if (gun.equals("Flintlock") && ammoFlintlock < maxFlintlock && reserveFlintlock > 0) {
            isReloading = true; reloadProgressFrames = 45; 
        } else if (gun.equals("Shotgun") && ammoShotgun < maxShotgun && reserveShotgun > 0) {
            isReloading = true; reloadProgressFrames = 95; 
        } else if (gun.equals("Machine Gun") && ammoMachineGun < maxMachineGun && reserveMachineGun > 0) {
            isReloading = true; reloadProgressFrames = 130; 
        }
    }

    private void updateProgressionInventory() {
        if (airdropsCollected >= 7) {
            inventory[0] = "Machine Gun";
            inventory[1] = "Shotgun";
            inventory[2] = "Flintlock";
            inventory[3] = "Pistol";
            inventory[4] = "Empty";
        } else if (airdropsCollected >= 4) {
            inventory[0] = "Shotgun";
            inventory[1] = "Flintlock";
            inventory[2] = "Pistol";
            inventory[3] = "Empty";
            inventory[4] = "Empty";
        } else if (airdropsCollected >= 2) {
            inventory[0] = "Flintlock";
            inventory[1] = "Pistol";
            inventory[2] = "Empty";
            inventory[3] = "Empty";
            inventory[4] = "Empty";
        } else {
            inventory[0] = "Pistol";
            inventory[1] = "Empty";
            inventory[2] = "Empty";
            inventory[3] = "Empty";
            inventory[4] = "Empty";
        }
    }

    private void processMeleeHit() {
        double scanDist = 0.1;
        while (scanDist < 1.3) {
            scanDist += 0.05;
            double checkX = playerX + Math.cos(playerAngle) * scanDist;
            double checkY = playerY + Math.sin(playerAngle) * scanDist;

            for (Zombie z : horde) {
                if (!z.alive) continue;
                double dx = checkX - z.x;
                double dy = checkY - z.y;
                if ((dx * dx + dy * dy) < (z.radius * z.radius)) {
                    z.currentHp -= 10; 
                    gunHitFeedbackFrames = 6;
                    if (z.currentHp <= 0) {
                        z.alive = false;
                        score += z.evolved ? 300 : 100;
                    }
                    return;
                }
            }
        }
    }

    private void processSingleBulletRay(String weaponType) {
        double currentCheckDist = 0.1;
        boolean rayImpact = false;
        int damageValue = 20; 

        if (weaponType.equals("Flintlock")) {
            damageValue = 100; 
        } else if (weaponType.equals("Machine Gun")) {
            damageValue = 180; 
        }

        while (currentCheckDist < 16.0 && !rayImpact) {
            currentCheckDist += 0.05;
            double checkX = playerX + Math.cos(playerAngle) * currentCheckDist;
            double checkY = playerY + Math.sin(playerAngle) * currentCheckDist;

            int mX = (int) checkX;
            int mY = (int) checkY;
            if (mX >= 0 && mX < mapWidth && mY >= 0 && mY < mapHeight && map[mY][mX] > 0) {
                break; 
            }

            for (Zombie z : horde) {
                if (!z.alive) continue;
                double segmentDistX = checkX - z.x;
                double segmentDistY = checkY - z.y;
                
                if ((segmentDistX * segmentDistX + segmentDistY * segmentDistY) < (z.radius * z.radius)) {
                    z.currentHp -= isAdminInvincible ? 200 : damageValue;
                    gunHitFeedbackFrames = 6; 
                    rayImpact = true;
                    if (z.currentHp <= 0) {
                        z.alive = false;
                        score += z.evolved ? 300 : 100;
                    }
                    break;
                }
            }
        }
    }

    private void processShotgunSpread() {
        int pellets = 6;
        for (int p = 0; p < pellets; p++) {
            double spreadAngle = playerAngle + ((Math.random() - 0.5) * 0.20);
            double currentCheckDist = 0.1;
            boolean pelletImpact = false;

            while (currentCheckDist < 10.0 && !pelletImpact) {
                currentCheckDist += 0.06; 
                double checkX = playerX + Math.cos(spreadAngle) * currentCheckDist;
                double checkY = playerY + Math.sin(spreadAngle) * currentCheckDist;

                int mX = (int) checkX;
                int mY = (int) checkY;
                if (mX >= 0 && mX < mapWidth && mY >= 0 && mY < mapHeight && map[mY][mX] > 0) {
                    break; 
                }

                for (Zombie z : horde) {
                    if (!z.alive) continue;
                    double segmentDistX = checkX - z.x;
                    double segmentDistY = checkY - z.y;
                    
                    if ((segmentDistX * segmentDistX + segmentDistY * segmentDistY) < (z.radius * z.radius)) {
                        z.currentHp -= isAdminInvincible ? 200 : 100; 
                        gunHitFeedbackFrames = 8; 
                        pelletImpact = true;
                        if (z.currentHp <= 0) {
                            z.alive = false;
                            score += z.evolved ? 300 : 100;
                        }
                        break;
                    }
                }
            }
        }
    }

    private void generateShipyardMaze() {
        map = new int[mapHeight][mapWidth];
        mapHeightData = new int[mapHeight][mapWidth];
        distanceGrid = new int[mapHeight][mapWidth];
        escapeNavigationGrid = new int[mapHeight][mapWidth];

        for (int y = 0; y < mapHeight; y++) {
            for (int x = 0; x < mapWidth; x++) {
                if (x == 0 || x == mapWidth - 1 || y == 0 || y == mapHeight - 1) {
                    map[y][x] = 1;
                    mapHeightData[y][x] = 4; 
                } else if (x % 3 == 0 && y % 3 == 0 && Math.random() > 0.35) {
                    map[y][x] = 1;
                    double roll = Math.random();
                    if (roll > 0.8) mapHeightData[y][x] = 3;
                    else if (roll > 0.4) mapHeightData[y][x] = 2;
                    else mapHeightData[y][x] = 1;
                } else {
                    map[y][x] = 0;
                    mapHeightData[y][x] = 0;
                }
            }
        }

        // Safety clear around player initial spawn area
        for (int y = 1; y <= 3; y++) {
            for (int x = 1; x <= 3; x++) {
                map[y][x] = 0;
                mapHeightData[y][x] = 0;
            }
        }
    }

    public void initLevelSession(boolean completeReset) {
        if (completeReset) {
            this.mapWidth = 24;
            this.mapHeight = 24;
            this.currentLevel = 1;
            this.score = 0;
            this.health = 100;
            this.airdropsCollected = 0;
            this.stamina = 100.0;
            this.isExhausted = false;
            
            this.ammoPistol = 12; this.reservePistol = 36;
            this.ammoFlintlock = 1; this.reserveFlintlock = 10;
            this.ammoShotgun = 6; this.reserveShotgun = 18;
            this.ammoMachineGun = 30; this.reserveMachineGun = 90;

            this.runStartTime = System.currentTimeMillis(); 
            this.totalElapsedTimeMillis = 0;
            this.gameWon = false;
            updateProgressionInventory();
            this.activeSlot = 0;
        } else {
            this.mapWidth += 4;
            this.mapHeight += 4;
        }

        this.levelStartTimeMillis = System.currentTimeMillis();
        this.airdropSpawnedForCurrentLevel = false;
        this.escapeBoatSpawned = false;
        this.levelSplashFrames = maxSplashFrames; 

        generateShipyardMaze();

        this.playerX = 1.5;
        this.playerY = 1.5;
        this.playerAngle = 0.5;
        this.isReloading = false;
        this.gameOver = false;
        this.damageCooldown = 0;
        this.muzzleFlashFrames = 0;
        this.isShooting = false;
        this.gunHitFeedbackFrames = 0;
        
        this.moveForward = false; this.moveBackward = false;
        this.strafeLeft = false; this.strafeRight = false;
        this.isSprinting = false;

        pickups.clear();
        updatePathfindingGrid();
        spawnWave(currentLevel);
        
        int baseLootCount = 4 + (currentLevel * 2);
        for (int i = 0; i < baseLootCount; i++) {
            spawnFloorItem(false);
        }
        
        if (robot != null) {
            robot.mouseMove(screenWidth / 2, screenHeight / 2);
        }
    }

    private void spawnFloorItem(boolean forceAirdrop) {
        boolean located = false;
        while (!located) {
            int rx = (int)(Math.random() * (mapWidth - 2)) + 1;
            int ry = (int)(Math.random() * (mapHeight - 2)) + 1;
            if (map[ry][rx] == 0) {
                Item item = new Item();
                item.x = rx + 0.5;
                item.y = ry + 0.5;
                item.isBandaid = (Math.random() > 0.4); 
                item.isAirdrop = forceAirdrop;
                pickups.add(item);
                located = true;
            }
        }
    }

    public void forceSkipLevel() {
        if (gameOver || gameWon) return;
        if (currentLevel < 10) {
            currentLevel++;
            score += 1000;
            initLevelSession(false);
        } else if (!escapeBoatSpawned) {
            escapeBoatSpawned = true;
            horde.clear(); 
            map[1][1] = 0; mapHeightData[1][1] = 0;
            map[1][2] = 0; mapHeightData[1][2] = 0;
            map[2][1] = 0; mapHeightData[2][1] = 0;
            updateEscapeNavigationGrid();
        }
    }

    private void updatePathfindingGrid() {
        computeBfsGrid((int) playerX, (int) playerY, distanceGrid);
    }

    private void updateEscapeNavigationGrid() {
        computeBfsGrid((int) boatX, (int) boatY, escapeNavigationGrid);
    }

    private void computeBfsGrid(int startX, int startY, int[][] targetGrid) {
        for (int y = 0; y < mapHeight; y++) {
            for (int x = 0; x < mapWidth; x++) {
                targetGrid[y][x] = Integer.MAX_VALUE;
            }
        }
        if (startX < 0 || startX >= mapWidth || startY < 0 || startY >= mapHeight) return;

        Queue<Point> queue = new LinkedList<>();
        targetGrid[startY][startX] = 0;
        queue.add(new Point(startX, startY));

        int[] dx = {0, 0, -1, 1};
        int[] dy = {-1, 1, 0, 0};

        while (!queue.isEmpty()) {
            Point current = queue.poll();
            int currentCost = targetGrid[current.y][current.x];

            for (int i = 0; i < 4; i++) {
                int nx = current.x + dx[i];
                int ny = current.y + dy[i];

                if (nx >= 0 && nx < mapWidth && ny >= 0 && ny < mapHeight) {
                    if (map[ny][nx] == 0 && targetGrid[ny][nx] == Integer.MAX_VALUE) {
                        targetGrid[ny][nx] = currentCost + 1;
                        queue.add(new Point(nx, ny));
                    }
                }
            }
        }
    }

    private void spawnWave(int waveNumber) {
        horde.clear();
        int targetCount = Math.min(4 + waveNumber, 15); 
        int spawned = 0;

        while (spawned < targetCount) {
            int rx = (int)(Math.random() * (mapWidth - 2)) + 1;
            int ry = (int)(Math.random() * (mapHeight - 2)) + 1;

            if (map[ry][rx] == 0 && (Math.abs(rx - playerX) > 3 || Math.abs(ry - playerY) > 3)) {
                Zombie z = new Zombie();
                z.x = rx + 0.5;
                z.y = ry + 0.5;
                
                if (waveNumber > 4) {
                    z.maxHp = 180; z.currentHp = 180;
                    z.speed = 0.042 + Math.min(0.02, waveNumber * 0.002);
                    z.evolved = true;
                } else {
                    z.maxHp = 100; z.currentHp = 100;
                    z.speed = 0.03 + Math.min(0.015, waveNumber * 0.002);
                    z.evolved = false;
                }
                horde.add(z);
                spawned++;
            }
        }
    }

    private String formatTimerDisplay(long totalMillis) {
        long totalSecs = totalMillis / 1000;
        long mins = totalSecs / 60;
        long secs = totalSecs % 60;
        long hundredths = (totalMillis % 1000) / 10;
        return String.format("%02d:%02d.%02d", mins, secs, hundredths);
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        if (gameOver || gameWon) return;

        if (isAdminInvincible) {
            this.health = 999;
            this.ammoPistol = maxPistol;
            this.ammoFlintlock = maxFlintlock;
            this.ammoShotgun = maxShotgun;
            this.ammoMachineGun = maxMachineGun;
        }

        long timeElapsedInLevel = System.currentTimeMillis() - levelStartTimeMillis;
        if (timeElapsedInLevel >= 60000 && !airdropSpawnedForCurrentLevel) {
            spawnFloorItem(true); 
            airdropSpawnedForCurrentLevel = true;
        }

        totalElapsedTimeMillis = System.currentTimeMillis() - runStartTime;

        if (levelSplashFrames > 0) levelSplashFrames--;
        if (gunHitFeedbackFrames > 0) gunHitFeedbackFrames--;

        // Check if player is giving physical movement inputs
        isAttemptingMovement = moveForward || moveBackward || strafeLeft || strafeRight;
        
        // --- STAMINA AND RECOVERY TICK ENGINE ---
        if (isSprinting && isAttemptingMovement && !isExhausted) {
            stamina -= 45.0 * 0.016; // Noticeable stamina reduction over frame updates
            if (stamina <= 0.0) {
                stamina = 0.0;
                isExhausted = true; // Lock sprinting capabilities completely out
            }
        } else {
            stamina += 22.0 * 0.016; // Charge stamina back up over time
            if (stamina >= maxStamina) {
                stamina = maxStamina;
                isExhausted = false; // Only release exhausted flag once fully back at 100%
            }
        }

        boolean actuallySprinting = isSprinting && isAttemptingMovement && !isExhausted;

        // Balance movement velocity multipliers cleanly (Sprint upgraded to 0.24 = 4x walk speed)
        double moveSpeed = isAdminFlying ? 0.24 : (actuallySprinting ? 0.24 : 0.06);
        double newX = playerX;
        double newY = playerY;

        if (moveForward) {
            newX += Math.cos(playerAngle) * moveSpeed;
            newY += Math.sin(playerAngle) * moveSpeed;
        }
        if (moveBackward) {
            newX -= Math.cos(playerAngle) * moveSpeed;
            newY -= Math.sin(playerAngle) * moveSpeed;
        }
        if (strafeLeft) {
            newX += Math.sin(playerAngle) * moveSpeed;
            newY -= Math.cos(playerAngle) * moveSpeed;
        }
        if (strafeRight) {
            newX -= Math.cos(playerAngle) * moveSpeed;
            newY += Math.cos(playerAngle) * moveSpeed;
        }

        if (newX < 0.5) newX = 0.5;
        if (newX > mapWidth - 0.5) newX = mapWidth - 0.5;
        if (newY < 0.5) newY = 0.5;
        if (newY > mapHeight - 0.5) newY = mapHeight - 0.5;

        if (isAdminFlying) {
            playerX = newX;
            playerY = newY;
        } else {
            if (map[(int)playerY][(int)newX] == 0) playerX = newX;
            if (map[(int)newY][(int)playerX] == 0) playerY = newY;
        }

        if (escapeBoatSpawned) {
            double distToBoatX = playerX - boatX;
            double distToBoatY = playerY - boatY;
            if (Math.sqrt(distToBoatX * distToBoatX + distToBoatY * distToBoatY) < 0.8) {
                gameWon = true;
                finalTimeFormatted = formatTimerDisplay(totalElapsedTimeMillis);
                repaint();
                return;
            }
        }

        for (int i = 0; i < pickups.size(); i++) {
            Item floorItem = pickups.get(i);
            if (floorItem.active) {
                double distanceX = playerX - floorItem.x;
                double distanceY = playerY - floorItem.y;
                if (Math.sqrt(distanceX * distanceX + distanceY * distanceY) < 0.65) {
                    floorItem.active = false;
                    if (floorItem.isAirdrop) {
                        airdropsCollected++;
                        updateProgressionInventory(); 
                        health = Math.min(100, health + 25);
                        reservePistol += 12; reserveFlintlock += 2; reserveShotgun += 6; reserveMachineGun += 30;
                    } else if (floorItem.isBandaid) {
                        health = Math.min(100, health + 25);
                    } else {
                        reservePistol += 12; reserveFlintlock += 2; reserveShotgun += 6; reserveMachineGun += 30;
                    }
                    pickups.remove(i);
                    break;
                }
            }
        }

        targetedFloorItem = null;
        double bestTargetDist = 2.5; 
        for (Item item : pickups) {
            if (!item.active) continue;
            double dx = item.x - playerX;
            double dy = item.y - playerY;
            double currentDist = Math.sqrt(dx*dx + dy*dy);
            if (currentDist < bestTargetDist) {
                double viewAngleToItem = Math.atan2(dy, dx);
                double angleDifference = viewAngleToItem - playerAngle;
                while (angleDifference < -Math.PI) angleDifference += Math.PI * 2;
                while (angleDifference > Math.PI) angleDifference -= Math.PI * 2;
                
                if (Math.abs(angleDifference) < 0.18) { 
                    targetedFloorItem = item;
                    bestTargetDist = currentDist;
                }
            }
        }

        if (isReloading) {
            reloadProgressFrames--;
            if (reloadProgressFrames <= 0) {
                String gun = inventory[activeSlot];
                if (gun.equals("Pistol")) {
                    int needed = maxPistol - ammoPistol; int load = Math.min(needed, reservePistol);
                    ammoPistol += load; reservePistol -= load;
                } else if (gun.equals("Flintlock")) {
                    int needed = maxFlintlock - ammoFlintlock; int load = Math.min(needed, reserveFlintlock);
                    ammoFlintlock += load; reserveFlintlock -= load;
                } else if (gun.equals("Shotgun")) {
                    int needed = maxShotgun - ammoShotgun; int load = Math.min(needed, reserveShotgun);
                    ammoShotgun += load; reserveShotgun -= load;
                } else if (gun.equals("Machine Gun")) {
                    int needed = maxMachineGun - ammoMachineGun; int load = Math.min(needed, reserveMachineGun);
                    ammoMachineGun += load; reserveMachineGun -= load;
                }
                isReloading = false;
            }
        }

        if (isShooting) {
            muzzleFlashFrames--;
            if (muzzleFlashFrames <= 0) isShooting = false;
        }

        animationTick++;
        pathUpdateTimer++;
        if (pathUpdateTimer % 10 == 0) {
            updatePathfindingGrid();
            if (escapeBoatSpawned) {
                updateEscapeNavigationGrid();
            }
        }

        boolean allDead = true;
        for (Zombie z : horde) {
            if (!z.alive) continue;
            allDead = false;

            double dx = playerX - z.x;
            double dy = playerY - z.y;
            double distance = Math.sqrt(dx * dx + dy * dy);

            if (distance > 0.45) {
                int zCellX = (int) z.x;
                int zCellY = (int) z.y;
                double targetMoveX = playerX;
                double targetMoveY = playerY;

                if (zCellX >= 0 && zCellX < mapWidth && zCellY >= 0 && zCellY < mapHeight) {
                    int bestCost = distanceGrid[zCellY][zCellX];
                    int nextX = zCellX;
                    int nextY = zCellY;
                    int[] rx = {0, 0, -1, 1};
                    int[] ry = {-1, 1, 0, 0};

                    for (int i = 0; i < 4; i++) {
                        int tx = zCellX + rx[i];
                        int ty = zCellY + ry[i];
                        if (tx >= 0 && tx < mapWidth && ty >= 0 && ty < mapHeight) {
                            if (distanceGrid[ty][tx] < bestCost) {
                                bestCost = distanceGrid[ty][tx];
                                nextX = tx; nextY = ty;
                            }
                        }
                    }
                    if (nextX != zCellX || nextY != zCellY) {
                        targetMoveX = nextX + 0.5;
                        targetMoveY = nextY + 0.5;
                    }
                }

                double moveVecX = targetMoveX - z.x;
                double moveVecY = targetMoveY - z.y;
                double moveDist = Math.sqrt(moveVecX * moveVecX + moveVecY * moveVecY);

                if (moveDist > 0.01) {
                    z.x += (moveVecX / moveDist) * z.speed;
                    z.y += (moveVecY / moveDist) * z.speed;
                }

                double zRadius = 0.3; 
                int testLeft = (int)(z.x - zRadius);
                int testRight = (int)(z.x + zRadius);
                int testTop = (int)(z.y - zRadius);
                int testBottom = (int)(z.y + zRadius);

                if (testLeft >= 0 && testRight < mapWidth && testTop >= 0 && testBottom < mapHeight) {
                    if (map[(int)z.y][testLeft] != 0)  z.x = (int)z.x + zRadius;
                    if (map[(int)z.y][testRight] != 0) z.x = (int)z.x + (1.0 - zRadius);
                    if (map[testTop][(int)z.x] != 0)  z.y = (int)z.y + zRadius;
                    if (map[testBottom][(int)z.x] != 0) z.y = (int)z.y + (1.0 - zRadius);
                }
            } else {
                if (damageCooldown <= 0 && !isAdminInvincible) {
                    health -= z.evolved ? 25 : 20; 
                    damageCooldown = 35;
                    if (health <= 0) { health = 0; gameOver = true; }
                }
            }
        }

        if (allDead && !gameOver && !escapeBoatSpawned) {
            if (currentLevel < 10) {
                currentLevel++;
                score += 1000;
                initLevelSession(false); 
            } else {
                escapeBoatSpawned = true;
                map[1][1] = 0; mapHeightData[1][1] = 0;
                map[1][2] = 0; mapHeightData[1][2] = 0;
                map[2][1] = 0; mapHeightData[2][1] = 0;
                updateEscapeNavigationGrid();
            }
        }

        if (damageCooldown > 0) damageCooldown--;
        repaint();
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        
        g.setColor(new Color(10, 12, 18)); 
        g.fillRect(0, 0, screenWidth, screenHeight / 2);
        
        for (int row = 0; row < screenHeight / 2; row += 4) {
            double floorDistance = (double) screenHeight / (2.0 * row + 0.0001);
            double shadowVal = Math.max(0.05, Math.min(1.0, 1.0 - (floorDistance / 14.0)));
            g.setColor(new Color((int)(20 * shadowVal), (int)(32 * shadowVal), (int)(42 * shadowVal)));
            g.fillRect(0, screenHeight / 2 + row, screenWidth, 4);
        }

        for (int x = 0; x < screenWidth; x++) {
            double rayAngle = (playerAngle - fov / 2.0) + ((double) x / (double) screenWidth) * fov;
            double distanceToWall = 0.0;
            boolean hitWall = false;
            boolean hitSide = false;

            double eyeX = Math.cos(rayAngle);
            double eyeY = Math.sin(rayAngle);
            double exactHitX = 0, exactHitY = 0;
            int testX = 0, testY = 0;

            while (!hitWall && distanceToWall < 20.0) {
                distanceToWall += 0.015; 
                exactHitX = playerX + eyeX * distanceToWall;
                exactHitY = playerY + eyeY * distanceToWall;
                testX = (int) exactHitX;
                testY = (int) exactHitY;

                if (testX < 0 || testX >= mapWidth || testY < 0 || testY >= mapHeight) {
                    hitWall = true; distanceToWall = 20.0;
                } else if (map[testY][testX] > 0) {
                    hitWall = true;
                    double blockTopX = exactHitX - testX;
                    double blockTopY = exactHitY - testY;
                    if (blockTopX < 0.02 || blockTopX > 0.98) hitSide = true;
                    if (blockTopY < 0.02 || blockTopY > 0.98) hitSide = false;
                }
            }

            double correctedDistance = distanceToWall * Math.cos(rayAngle - playerAngle);
            if (correctedDistance < 0.1) correctedDistance = 0.1;
            depthBuffer[x] = correctedDistance;

            if (distanceToWall >= 20.0) continue;

            int stackHeight = mapHeightData[testY][testX];
            int singleBoxHeight = (int) (screenHeight / correctedDistance);

            double wallTextureCoord = hitSide ? exactHitY : exactHitX;
            wallTextureCoord -= Math.floor(wallTextureCoord); 

            double shadow = Math.max(0.02, Math.min(1.0, 1.0 - (correctedDistance / 16.0)));
            if (hitSide) shadow *= 0.75; 

            int wallAlpha = isAdminFlying ? 135 : 255;

            for (int h = 0; h < stackHeight; h++) {
                int ceiling = (screenHeight / 2) - (singleBoxHeight / 2) - (h * singleBoxHeight);
                int floor = (screenHeight / 2) + (singleBoxHeight / 2) - (h * singleBoxHeight);

                int baseR = 140, baseG = 40, baseB = 30; 
                int colorSeed = (testX * 7 + testY * 13 + h * 31) % 4;
                if (colorSeed == 1) { baseR = 25; baseG = 65; baseB = 120; } 
                else if (colorSeed == 2) { baseR = 30; baseG = 85; baseB = 55; }
                else if (colorSeed == 3) { baseR = 170; baseG = 110; baseB = 25; } 

                for (int y = ceiling; y < floor; y++) {
                    if (y < 0 || y >= screenHeight) continue;
                    double wallYNorm = (double)(y - ceiling) / singleBoxHeight;
                    int r = baseR; int gColor = baseG; int b = baseB;
                    
                    double ridgeWave = Math.sin(wallTextureCoord * 14.0 * Math.PI);
                    if (ridgeWave < -0.2) {
                        r = (int)(r * 0.6); gColor = (int)(gColor * 0.6); b = (int)(b * 0.6); 
                    } else if (ridgeWave > 0.6) {
                        r = Math.min(255, (int)(r * 1.3)); gColor = Math.min(255, (int)(gColor * 1.3)); b = Math.min(255, (int)(b * 1.3)); 
                    }

                    boolean isEdgePillar = (wallTextureCoord < 0.06 || wallTextureCoord > 0.94);
                    boolean isHorizontalBrim = (wallYNorm < 0.05 || wallYNorm > 0.95);

                    if (isEdgePillar || isHorizontalBrim) {
                        r = (int)(baseR * 0.35); gColor = (int)(baseG * 0.35); b = (int)(baseB * 0.35); 
                    }

                    g.setColor(new Color((int)(r * shadow), (int)(gColor * shadow), (int)(b * shadow), wallAlpha));
                    g.drawLine(x, y, x, y);
                }
            }

            for (int y = screenHeight / 2 + 1; y < screenHeight; y++) {
                double floorDist = (double) screenHeight / (2.0 * y - screenHeight + 0.0001);
                double straightFloorDist = floorDist / Math.cos(rayAngle - playerAngle);

                if (straightFloorDist < correctedDistance) {
                    double fX = playerX + Math.cos(rayAngle) * straightFloorDist;
                    double fY = playerY + Math.sin(rayAngle) * straightFloorDist;
                    int cellX = (int) fX;
                    int cellY = (int) fY;

                    if (cellX >= 0 && cellX < mapWidth && cellY >= 0 && cellY < mapHeight) {
                        if (escapeBoatSpawned) {
                            int cost = escapeNavigationGrid[cellY][cellX];
                            if (cost != Integer.MAX_VALUE) {
                                double subX = fX - cellX;
                                double subY = fY - cellY;
                                if (subX > 0.43 && subX < 0.57 && subY > 0.43 && subY < 0.57) {
                                    double fShadow = Math.max(0.1, Math.min(1.0, 1.0 - (straightFloorDist / 12.0)));
                                    g.setColor(new Color(0, (int)(220 * fShadow), (int)(255 * fShadow)));
                                    g.fillRect(x, y, 1, 1);
                                }
                            }
                        }
                        if (cellX <= 2 && cellY <= 2) {
                            double fShadow = Math.max(0.05, Math.min(1.0, 1.0 - (straightFloorDist / 14.0)));
                            int waterB = (int)((160 + 40 * Math.sin(fX * 3.0 + animationTick * 0.1)) * fShadow);
                            int waterG = (int)((80 + 20 * Math.cos(fY * 3.0 + animationTick * 0.08)) * fShadow);
                            g.setColor(new Color(10, waterG, waterB));
                            g.fillRect(x, y, 1, 1);
                        }
                    }
                }
            }
        }

        class RenderableEntity {
            double spriteX, spriteY;
            double actualDistance;
            boolean isZombie;
            boolean isEscapeBoat;
            Object ref;
        }
        ArrayList<RenderableEntity> entities = new ArrayList<>();

        for (Zombie z : horde) {
            if (!z.alive) continue;
            double sVecX = z.x - playerX; double sVecY = z.y - playerY;
            RenderableEntity ent = new RenderableEntity();
            ent.spriteX = Math.cos(playerAngle) * sVecY - Math.sin(playerAngle) * sVecX;
            ent.spriteY = Math.sin(playerAngle) * sVecY + Math.cos(playerAngle) * sVecX;
            ent.actualDistance = Math.sqrt(sVecX*sVecX + sVecY*sVecY);
            ent.isZombie = true; ent.isEscapeBoat = false; ent.ref = z;
            entities.add(ent);
        }

        for (Item item : pickups) {
            if (!item.active) continue;
            double sVecX = item.x - playerX; double sVecY = item.y - playerY;
            RenderableEntity ent = new RenderableEntity();
            ent.spriteX = Math.cos(playerAngle) * sVecY - Math.sin(playerAngle) * sVecX;
            ent.spriteY = Math.sin(playerAngle) * sVecY + Math.cos(playerAngle) * sVecX;
            ent.actualDistance = Math.sqrt(sVecX*sVecX + sVecY*sVecY);
            ent.isZombie = false; ent.isEscapeBoat = false; ent.ref = item;
            entities.add(ent);
        }

        if (escapeBoatSpawned) {
            double bVecX = boatX - playerX; double bVecY = boatY - playerY;
            RenderableEntity ent = new RenderableEntity();
            ent.spriteX = Math.cos(playerAngle) * bVecY - Math.sin(playerAngle) * bVecX;
            ent.spriteY = Math.sin(playerAngle) * bVecY + Math.cos(playerAngle) * bVecX;
            ent.actualDistance = Math.sqrt(bVecX * bVecX + bVecY * bVecY);
            ent.isZombie = false; ent.isEscapeBoat = true; ent.ref = null;
            entities.add(ent);
        }

        entities.sort((e1, e2) -> Double.compare(e2.actualDistance, e1.actualDistance));

        for (RenderableEntity ent : entities) {
            if (ent.spriteY <= 0.2) continue;

            int spriteScreenX = (int) ((screenWidth / 2) * (1 + ent.spriteX / ent.spriteY));
            int spriteSize = Math.abs((int) (screenHeight / ent.spriteY));
            double zShadow = Math.max(0.1, Math.min(1.0, 1.0 - (ent.actualDistance / 14.0)));

            if (ent.isEscapeBoat) {
                int startY = (screenHeight / 2) + (spriteSize / 6);
                int startX = spriteScreenX - (int)(spriteSize * 0.6);
                int boatW = (int)(spriteSize * 1.2);
                int boatH = spriteSize / 3;

                startY += (int)(4 * Math.sin(animationTick * 0.1));

                for (int stripe = startX; stripe < startX + boatW; stripe++) {
                    if (stripe >= 0 && stripe < screenWidth && ent.spriteY < depthBuffer[stripe]) {
                        double stripPct = (double)(stripe - startX) / boatW;
                        double hullShading = zShadow * Math.cos((stripPct - 0.5) * Math.PI);

                        g.setColor(new Color((int)(210 * hullShading), (int)(215 * hullShading), (int)(220 * hullShading)));
                        int localHullTop = startY - (int)(boatH * (1.0 - Math.sin(stripPct * Math.PI) * 0.3));
                        g.fillRect(stripe, localHullTop, 1, (startY + boatH) - localHullTop);

                        if (stripPct > 0.3 && stripPct < 0.7) {
                            g.setColor(new Color((int)(40 * hullShading), (int)(50 * hullShading), (int)(65 * hullShading)));
                            g.fillRect(stripe, localHullTop - (int)(boatH * 0.8), 1, (int)(boatH * 0.8));
                            if (stripPct > 0.35 && stripPct < 0.45 || stripPct > 0.55 && stripPct < 0.65) {
                                g.setColor(Color.CYAN);
                                g.fillRect(stripe, localHullTop - (int)(boatH * 0.6), 1, boatH / 3);
                            }
                        }
                    }
                }
            } else if (ent.isZombie) {
                int startY = (screenHeight / 2) - (spriteSize / 2);
                int startX = spriteScreenX - (spriteSize / 2);

                for (int stripe = startX; stripe < startX + spriteSize; stripe++) {
                    if (stripe >= 0 && stripe < screenWidth && ent.spriteY < depthBuffer[stripe]) {
                        double stripPct = (double)(stripe - startX) / spriteSize;
                        double finalShading = zShadow * Math.cos((stripPct - 0.5) * Math.PI);

                        int headBottom = startY + (spriteSize / 4);
                        int chestBottom = startY + (spriteSize / 2);
                        int waistBottom = startY + (int)(spriteSize * 0.7);
                        int feetBottom = startY + spriteSize;

                        int skinR = 40, skinG = 110, skinB = 45;      
                        int clothesR = 85, clothesG = 60, clothesB = 55; 
                        Color eyeColor = Color.RED;

                        Zombie z = (Zombie) ent.ref;
                        if (z.evolved) {
                            skinR = 30; skinG = 35; skinB = 55;          
                            clothesR = 100; clothesG = 30; clothesB = 25; 
                            eyeColor = Color.CYAN;                      
                        }

                        if (stripPct > 0.35 && stripPct < 0.65) {
                            g.setColor(new Color((int)(skinR * finalShading), (int)(skinG * finalShading), (int)(skinB * finalShading))); 
                            g.fillRect(stripe, startY, 1, headBottom - startY); 
                            g.setColor(eyeColor); 
                            if (stripPct > 0.44 && stripPct < 0.48 || stripPct > 0.52 && stripPct < 0.56) {
                                g.fillRect(stripe, startY + (spriteSize / 10), 1, Math.max(1, spriteSize / 28));
                            }
                        }
                        if (stripPct > 0.25 && stripPct < 0.75) {
                            g.setColor(new Color((int)(clothesR * finalShading), (int)(clothesG * finalShading), (int)(clothesB * finalShading))); 
                            g.fillRect(stripe, headBottom, 1, chestBottom - headBottom); 
                        }
                        if (stripPct > 0.28 && stripPct < 0.72) {
                            g.setColor(new Color((int)(30 * finalShading), (int)(40 * finalShading), (int)(45 * finalShading))); 
                            g.fillRect(stripe, chestBottom, 1, waistBottom - chestBottom); 
                        }
                        int legSwing = (int)(Math.sin(animationTick * 0.28) * (spriteSize / 9));
                        g.setColor(new Color((int)(15 * finalShading), (int)(18 * finalShading), (int)(22 * finalShading)));
                        if (stripPct > 0.28 && stripPct < 0.48) g.fillRect(stripe, waistBottom, 1, (feetBottom - (legSwing > 0 ? legSwing : 0)) - waistBottom);
                        if (stripPct > 0.52 && stripPct < 0.72) g.fillRect(stripe, waistBottom, 1, (feetBottom - (legSwing < 0 ? -legSwing : 0)) - waistBottom);
                    }
                }
            } else {
                Item item = (Item) ent.ref;
                int itemSize = spriteSize / 3; 
                int startY = (screenHeight / 2) + (spriteSize / 4) - (itemSize / 2);
                int startX = spriteScreenX - (itemSize / 2);

                for (int stripe = startX; stripe < startX + itemSize; stripe++) {
                    if (stripe >= 0 && stripe < screenWidth && ent.spriteY < depthBuffer[stripe]) {
                        double localShading = zShadow * Math.cos(((double)(stripe - startX) / itemSize - 0.5) * Math.PI);

                        if (item.isAirdrop) {
                            g.setColor(new Color((int)(220 * localShading), (int)(140 * localShading), (int)(15 * localShading)));
                            g.fillRect(stripe, startY - itemSize, 1, itemSize * 2);
                            g.setColor(Color.WHITE);
                            g.fillRect(stripe, startY - (int)(itemSize * 1.5), 1, 3);
                        } else if (item.isBandaid) { 
                            g.setColor(new Color((int)(220 * localShading), (int)(220 * localShading), (int)(225 * localShading)));
                            g.fillRect(stripe, startY, 1, itemSize);
                            g.setColor(Color.RED);
                            if (stripe >= startX + (itemSize/2) - (itemSize/10) && stripe <= startX + (itemSize/2) + (itemSize/10)) g.fillRect(stripe, startY + itemSize/4, 1, itemSize/2);
                        } else { 
                            g.setColor(new Color((int)(45 * localShading), (int)(75 * localShading), (int)(35 * localShading)));
                            g.fillRect(stripe, startY, 1, itemSize);
                        }
                    }
                }
            }
        }

        if (damageCooldown > 22) {
            g.setColor(new Color(180, 0, 0, 95)); g.fillRect(0, 0, screenWidth, screenHeight);
        }

        int blockSize = isMapExpanded ? Math.max(6, (screenHeight - 160) / Math.max(mapWidth, mapHeight)) : 4;
        int totalMapWidth = mapWidth * blockSize;
        int totalMapHeight = mapHeight * blockSize;
        
        int mapOffsetX = isMapExpanded ? (screenWidth / 2) - (totalMapWidth / 2) : screenWidth - totalMapWidth - 30;
        int mapOffsetY = isMapExpanded ? (screenHeight / 2) - (totalMapHeight / 2) : 30;

        g.setColor(new Color(0, 0, 0, isMapExpanded ? 240 : 185));
        g.fillRect(mapOffsetX - 8, mapOffsetY - 8, totalMapWidth + 16, totalMapHeight + 16);
        g.setColor(isMapExpanded ? Color.CYAN : Color.DARK_GRAY);
        g.drawRect(mapOffsetX - 8, mapOffsetY - 8, totalMapWidth + 16, totalMapHeight + 16);

        for (int my = 0; my < mapHeight; my++) {
            for (int mx = 0; mx < mapWidth; mx++) {
                if (map[my][mx] > 0) {
                    int hVal = mapHeightData[my][mx];
                    g.setColor(new Color(35 + (hVal * 25), 40 + (hVal * 15), 50 + (hVal * 10)));
                    g.fillRect(mapOffsetX + (mx * blockSize), mapOffsetY + (my * blockSize), blockSize, blockSize);
                } else if (escapeBoatSpawned && mx <= 2 && my <= 2) {
                    g.setColor(new Color(15, 70, 140)); 
                    g.fillRect(mapOffsetX + (mx * blockSize), mapOffsetY + (my * blockSize), blockSize, blockSize);
                }
            }
        }

        for (Item item : pickups) {
            if (item.active) {
                g.setColor(item.isAirdrop ? Color.ORANGE : (item.isBandaid ? Color.WHITE : Color.YELLOW));
                g.fillRect(mapOffsetX + (int)(item.x * blockSize) - 1, mapOffsetY + (int)(item.y * blockSize) - 1, Math.max(3, blockSize/2), Math.max(3, blockSize/2));
            }
        }

        int pMapX = mapOffsetX + (int)(playerX * blockSize);
        int pMapY = mapOffsetY + (int)(playerY * blockSize);
        g.setColor((isAdminInvincible || isAdminFlying) ? Color.CYAN : Color.RED); g.fillRect(pMapX - 2, pMapY - 2, 5, 5);
        g.drawLine(pMapX, pMapY, pMapX + (int)(Math.cos(playerAngle) * (isMapExpanded ? 25 : 9)), pMapY + (int)(Math.sin(playerAngle) * (isMapExpanded ? 25 : 9)));

        if (escapeBoatSpawned) {
            g.setColor(Color.WHITE);
            g.drawRect(mapOffsetX + (int)(boatX * blockSize) - 2, mapOffsetY + (int)(boatY * blockSize) - 2, 5, 5);
        }

        for (Zombie z : horde) {
            if (z.alive) {
                g.setColor(z.evolved ? Color.MAGENTA : Color.GREEN);
                g.fillRect(mapOffsetX + (int)(z.x * blockSize) - 1, mapOffsetY + (int)(z.y * blockSize) - 1, 4, 4);
            }
        }

        g.setColor(Color.RED); g.setFont(new Font("Courier", Font.BOLD, 22)); 
        g.drawString("SCORE: " + score, 30, 45);
        
        g.setColor(Color.WHITE);
        g.drawString("TIME : " + formatTimerDisplay(totalElapsedTimeMillis), 30, 75);
        g.drawString("AIRDROPS: " + airdropsCollected, 30, 105);
        
        if (isAdminInvincible) {
            g.setColor(Color.CYAN);
            g.drawString("HEALTH: INFINITE (GODMODE)", 30, 140);
            g.drawString("AMMO  : UNLIMITED", 30, 175);
        } else {
            g.setColor(health > 35 ? Color.GREEN : Color.RED);
            g.drawString("HEALTH: " + health + "%", 30, 140);

            // STAMINA UI RENDER OVERLAY
            if (isExhausted) {
                g.setColor(Color.RED);
                g.drawString("STAMINA: EXHAUSTED (RECOVERING...)", 30, 175);
            } else {
                g.setColor(new Color(0, 190, 255));
                g.drawString("STAMINA: " + (int)stamina + "%", 30, 175);
            }
            g.setColor(Color.DARK_GRAY);
            g.fillRect(30, 185, 200, 8);
            g.setColor(isExhausted ? Color.RED : new Color(0, 190, 255));
            g.fillRect(30, 185, (int)(stamina * 2), 8);
            
            g.setColor(Color.ORANGE);
            String currentGun = inventory[activeSlot];
            if (currentGun.equals("Empty")) currentGun = "Hands";

            String weaponText = "";
            if (isReloading) {
                weaponText = "RELOADING " + currentGun.toUpperCase() + "...";
            } else if (currentGun.equals("Hands")) {
                weaponText = "WEAPON: MELEE FISTS [NO AMMO]";
            } else if (currentGun.equals("Pistol")) {
                weaponText = "MAGAZINE: " + ammoPistol + " / " + reservePistol + " [PISTOL]";
            } else if (currentGun.equals("Flintlock")) {
                weaponText = "CHAMBER: " + ammoFlintlock + " / " + reserveFlintlock + " [FLINTLOCK]";
            } else if (currentGun.equals("Shotgun")) {
                weaponText = "TUBESEL: " + ammoShotgun + " / " + reserveShotgun + " [SHOTGUN]";
            } else if (currentGun.equals("Machine Gun")) {
                weaponText = "BELTFEED: " + ammoMachineGun + " / " + reserveMachineGun + " [MACHINE GUN]";
            }
            g.drawString(weaponText, 30, 215);
        }

        int barY = screenHeight - 110;
        int barItemWidth = 110;
        g.setFont(new Font("Courier", Font.BOLD, 12));
        for (int i = 0; i < 5; i++) {
            int barX = 30 + (i * (barItemWidth + 12));
            if (i == activeSlot) {
                g.setColor(new Color(0, 225, 255, 90));
                g.fillRect(barX, barY, barItemWidth, 50);
                g.setColor(Color.CYAN);
                g.drawRect(barX, barY, barItemWidth, 50);
            } else {
                g.setColor(new Color(30, 30, 35, 160));
                g.fillRect(barX, barY, barItemWidth, 50);
                g.setColor(Color.GRAY);
                g.drawRect(barX, barY, barItemWidth, 50);
            }
            g.setColor(Color.WHITE);
            g.drawString("[" + (i + 1) + "]", barX + 6, barY + 18);
            
            String displayedItemName = inventory[i];
            if (displayedItemName.equals("Empty")) {
                g.setColor(Color.LIGHT_GRAY);
                g.drawString("Hands (Melee)", barX + 6, barY + 38);
            } else {
                g.setColor(Color.GREEN);
                g.drawString(displayedItemName, barX + 6, barY + 38);
            }
        }

        g.setColor(Color.LIGHT_GRAY);
        g.setFont(new Font("Courier", Font.PLAIN, 14));
        g.drawString("[P] Godmode | [H] Noclip Flight | [L] Skip Level | [Q] Toggle Map Overlay | [R] Reload Gun | [Shift] Sprint", 30, screenHeight - 40);

        if (levelSplashFrames > 0) {
            g.setFont(new Font("Courier", Font.BOLD, 64));
            String titleText = "LEVEL " + currentLevel;
            if (currentLevel == 10) titleText = "FINAL LEVEL: ESCAPE SHIPYARD";
            
            int alpha = levelSplashFrames < 25 ? (int)(levelSplashFrames * (255.0 / 25.0)) : 255;
            g.setColor(new Color(0, 0, 0, alpha));
            g.drawString(titleText, screenWidth / 2 - 200 + 4, screenHeight / 3 + 4);
            g.setColor(new Color(255, 255, 255, alpha));
            if (currentLevel == 10) g.setColor(new Color(230, 50, 40, alpha));
            g.drawString(titleText, screenWidth / 2 - 200, screenHeight / 3);
        }

        g.setColor(Color.GREEN);
        g.drawOval(screenWidth / 2 - 8, screenHeight / 2 - 8, 16, 16);
        g.drawLine(screenWidth / 2, screenHeight / 2 - 12, screenWidth / 2, screenHeight / 2 - 4);
        g.drawLine(screenWidth / 2, screenHeight / 2 + 4, screenWidth / 2, screenHeight / 2 + 12);
        g.drawLine(screenWidth / 2 - 12, screenHeight / 2, screenWidth / 2 - 4, screenHeight / 2);
        g.drawLine(screenWidth / 2 + 4, screenHeight / 2, screenWidth / 2 + 12, screenHeight / 2);

        String activeWeapon = inventory[activeSlot];
        if (activeWeapon.equals("Empty")) activeWeapon = "Hands";

        boolean renderingSprintingPosition = isSprinting && isAttemptingMovement && !isExhausted;
        int recoilOffset = isShooting ? muzzleFlashFrames * 12 : 0;
        int baseGunX = screenWidth - 320 + (renderingSprintingPosition ? 25 : 0);
        int baseGunY = screenHeight - 120 + recoilOffset;

        Color gunSteel = new Color(50, 53, 58);
        Color handleWood = new Color(110, 68, 38);
        if (gunHitFeedbackFrames > 0) {
            gunSteel = new Color(25, 130, 255);
        }

        if (isShooting && !activeWeapon.equals("Hands")) {
            g.setColor(new Color(255, 145, 30, 240));
            int[] flashX = {screenWidth - 380, screenWidth - 450, screenWidth - 310};
            int[] flashY = {screenHeight - 320 - recoilOffset, screenHeight - 410 - recoilOffset, screenHeight - 400 - recoilOffset};
            g.fillPolygon(flashX, flashY, 3);
        }

        if (activeWeapon.equals("Hands")) {
            g.setColor(new Color(220, 160, 130));
            int combatPunch = isShooting ? muzzleFlashFrames * 25 : 0;
            g.fillOval(screenWidth - 420 - combatPunch, screenHeight - 250 - combatPunch, 110, 90);
            g.fillRect(screenWidth - 370 - combatPunch, screenHeight - 210, 120, 300);
        } 
        else if (activeWeapon.equals("Pistol")) {
            g.setColor(new Color(30, 31, 33));
            g.fillRect(baseGunX + 50, baseGunY - 60, 50, 130); 
            g.setColor(gunSteel);
            g.fillRect(baseGunX - 40, baseGunY - 90, 140, 40);  
        } 
        else if (activeWeapon.equals("Flintlock")) {
            g.setColor(handleWood);
            g.fillRect(baseGunX + 20, baseGunY - 70, 60, 140); 
            g.setColor(new Color(210, 180, 50)); 
            g.fillRect(baseGunX - 10, baseGunY - 20, 35, 15);
            g.setColor(gunSteel.darker());
            g.fillRect(baseGunX - 120, baseGunY - 75, 150, 22); 
        } 
        else if (activeWeapon.equals("Shotgun")) {
            g.setColor(new Color(25, 26, 28));
            g.fillRect(baseGunX, baseGunY - 140, 160, 180);
            g.setColor(gunSteel);
            g.fillRect(baseGunX - 70, baseGunY - 150, 110, 75);
            g.setColor(gunSteel.darker());
            g.fillRect(baseGunX - 220, baseGunY - 142, 160, 24); 
            g.setColor(handleWood);
            int pumpSlide = isReloading ? 30 : 0;
            g.fillRect(baseGunX - 140 + pumpSlide, baseGunY - 126, 75, 26);
        } 
        else if (activeWeapon.equals("Machine Gun")) {
            g.setColor(new Color(15, 15, 17));
            g.fillRect(baseGunX - 40, baseGunY - 160, 210, 210);
            g.setColor(gunSteel.darker());
            g.fillRect(baseGunX - 290, baseGunY - 130, 260, 45); 
            g.setColor(Color.YELLOW); 
            g.fillRect(baseGunX - 30, baseGunY - 80, 50, 20);
        }

        if (gameWon) {
            g.setColor(new Color(10, 22, 15, 245)); 
            g.fillRect(0, 0, screenWidth, screenHeight);
            g.setColor(Color.GREEN); 
            g.setFont(new Font("Courier", Font.BOLD, 75));
            g.drawString("VICTORY", screenWidth / 2 - 160, screenHeight / 2 - 60);
            g.setFont(new Font("Courier", Font.BOLD, 26)); 
            g.setColor(Color.WHITE);
            g.drawString("FINAL COMPLETION TIME: " + finalTimeFormatted, screenWidth / 2 - 220, screenHeight / 2 + 10);
            g.drawString("SURVIVAL SCORE ACHIEVED: " + score, screenWidth / 2 - 200, screenHeight / 2 + 50);
            return;
        }

        if (gameOver) {
            g.setColor(new Color(12, 2, 2, 245)); 
            g.fillRect(0, 0, screenWidth, screenHeight);
            g.setColor(Color.RED); 
            g.setFont(new Font("Courier", Font.BOLD, 75));
            g.drawString("YOU DIED", screenWidth / 2 - 170, screenHeight / 2 - 60);
            g.setFont(new Font("Courier", Font.BOLD, 26)); 
            g.setColor(Color.WHITE);
            g.drawString("FAILED ON LEVEL: " + currentLevel, screenWidth / 2 - 140, screenHeight / 2 + 10);
        }
    }

    public static void main(String[] args) {
        JFrame frame = new JFrame();
        FpsGame game = new FpsGame();
        frame.add(game); frame.setUndecorated(true); frame.setResizable(false);
        GraphicsEnvironment.getLocalGraphicsEnvironment().getDefaultScreenDevice().setFullScreenWindow(frame);
    }
}
