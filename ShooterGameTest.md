//Dont copy in preview mode, copy in code tab pls

// This is the game that I asked Gemini to make before making the final product, this game is very simple and lets me build on the idea on jGrasp and it introduced better graphics through jSwing.
//Use this as a test, if your computer can run this very smoothly, then it should be able to handle that actual game

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;
import java.util.ArrayList;
import java.util.Random;

public class ShooterGame extends JPanel implements ActionListener {
    private int width = 800;
    private int height = 600;
    private Timer gameTimer;
    private Random rand;
    private ArrayList<Target> targets;
    private int score = 0;
    
    // Mouse coordinates tracking
    private int mouseX = 0;
    private int mouseY = 0;

    public ShooterGame() {
        this.setPreferredSize(new Dimension(width, height));
        this.setBackground(Color.DARK_GRAY);
        
        rand = new Random();
        targets = new ArrayList<>();
        
        // Hide the default mouse cursor so we only see our custom crosshair
        setCursor(getToolkit().createCustomCursor(
            new java.awt.image.BufferedImage(1, 1, java.awt.image.BufferedImage.TYPE_INT_ARGB), 
            new Point(0, 0), "invisible"));

        // Direct Mouse Trackers (Pixel Perfect)
        addMouseMotionListener(new MouseMotionAdapter() {
            @Override
            public void mouseMoved(MouseEvent e) {
                mouseX = e.getX();
                mouseY = e.getY();
            }
            @Override
            public void mouseDragged(MouseEvent e) {
                mouseX = e.getX();
                mouseY = e.getY();
            }
        });

        addMouseListener(new MouseAdapter() {
            @Override
            public void mousePressed(MouseEvent e) {
                int cx = e.getX();
                int cy = e.getY();
                
                // Check if we hit any target
                for (Target t : targets) {
                    if (t.isHit(cx, cy)) {
                        score += 10;
                        break; // Stop checking after one hit
                    }
                }
            }
        });

        // Start native game loop timer (~60 updates per second)
        gameTimer = new Timer(16, this);
        gameTimer.start();
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        // 1. Randomly spawn targets (approx 2% chance per frame, max 5)
        if (rand.nextDouble() < 0.02 && targets.size() < 5) {
            int rx = rand.nextInt(width - 100) + 50;
            int ry = rand.nextInt(height - 100) + 50;
            targets.add(new Target(rx, ry, 30));
        }

        // 2. Clean up dead targets safely
        for (int i = targets.size() - 1; i >= 0; i--) {
            if (!targets.get(i).isAlive()) {
                targets.remove(i);
            }
        }

        // 3. Force screen refresh
        repaint();
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);
        
        // Smooth out the graphics rendering (Anti-aliasing)
        Graphics2D g2d = (Graphics2D) g;
        g2d.setRenderingHint(RenderingHints.KEY_ANTIALIASING, RenderingHints.VALUE_ANTIALIAS_ON);

        // Draw active targets
        for (Target t : targets) {
            t.draw(g);
        }

        // Draw Score UI
        g.setColor(Color.GREEN);
        g.setFont(new Font("Courier", Font.BOLD, 24));
        g.drawString("SCORE: " + score, 20, 40);

        // Draw Custom Crosshair
        g.setColor(Color.CYAN);
        g.drawOval(mouseX - 15, mouseY - 15, 30, 30);
        g.drawLine(mouseX - 20, mouseY, mouseX + 20, mouseY);
        g.drawLine(mouseX, mouseY - 20, mouseX, mouseY + 20);
    }

    // Main window setup launcher
    public static void main(String[] args) {
        JFrame frame = new JFrame("Pro Shooter Game");
        ShooterGame gamePanel = new ShooterGame();
        frame.add(gamePanel);
        frame.pack();
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLocationRelativeTo(null);
        frame.setVisible(true);
    }
}

// ==========================================
// THE CLEAN TARGET CLASS
// ==========================================
class Target {
    private int x;
    private int y;
    private int radius;
    private boolean alive;

    public Target(int x, int y, int radius) {
        this.x = x;
        this.y = y;
        this.radius = radius;
        this.alive = true;
    }

    public void draw(Graphics g) {
        if (alive) {
            g.setColor(Color.RED);
            g.fillOval(x - radius, y - radius, radius * 2, radius * 2);
            g.setColor(Color.WHITE);
            g.fillOval(x - (radius / 2), y - (radius / 2), radius, radius);
        }
    }

    public boolean isHit(int mouseX, int mouseY) {
        if (!alive) return false;
        int dx = mouseX - this.x;
        int dy = mouseY - this.y;
        if ((dx * dx) + (dy * dy) <= (radius * radius)) {
            alive = false;
            return true;
        }
        return false;
    }

    public boolean isAlive() {
        return alive;
    }
}
