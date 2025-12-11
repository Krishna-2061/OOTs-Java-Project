package EmployeePayroll;

import javax.swing.*;
import javax.swing.border.EmptyBorder;
import javax.swing.table.DefaultTableModel;
import java.awt.*;
import java.awt.event.*;
import java.io.*;
import java.security.MessageDigest;
import java.security.NoSuchAlgorithmException;
import java.time.LocalDate;
import java.time.format.DateTimeFormatter;
import java.util.ArrayList;
import java.util.Base64;

/**
 * Enhanced EmployeePayrollSystem.java
 * All UI visibility issues fixed - proper colors and contrast throughout
 */
public class EmployeePayrollSystem extends JFrame {

    // Data files
    private static final String USERS_FILE = "users.dat";
    private static final String EMPLOYEES_FILE = "employees.dat";

    // Runtime data
    private ArrayList<User> users;
    private ArrayList<Employee> employees;
    private User currentUser;

    // UI components
    private CardLayout contentCard;
    private JPanel contentPanel;
    private JLabel lblWelcomeName;

    // Colors & fonts - improved for visibility
    private final Color NAV_BG = new Color(18, 33, 88);
    private final Color NAV_BUTTON_BG = new Color(30, 50, 110);
    private final Color NAV_BUTTON_HOVER = new Color(44, 120, 255);
    private final Color BUTTON_PRIMARY = new Color(44, 120, 255);
    private final Color BUTTON_SECONDARY = new Color(108, 117, 125);
    private final Color BUTTON_TEXT = Color.WHITE;
    private final Color CONTENT_BG = Color.WHITE;
    private final Color SUCCESS_COLOR = new Color(40, 167, 69);
    private final Color ERROR_COLOR = new Color(220, 53, 69);
    private final Font TITLE_FONT = new Font("Segoe UI", Font.BOLD, 20);
    private final Font NORMAL_FONT = new Font("Segoe UI", Font.PLAIN, 14);
    private final Font MENU_FONT = new Font("Segoe UI", Font.BOLD, 14);

    public EmployeePayrollSystem() {
        users = readData(USERS_FILE);
        if (users == null) users = new ArrayList<>();
        employees = readData(EMPLOYEES_FILE);
        if (employees == null) employees = new ArrayList<>();

        SwingUtilities.invokeLater(() -> showAuthDialog());
    }

    // -------------------------
    // Password Hashing Utility
    // -------------------------
    private String hashPassword(String password) {
        try {
            MessageDigest md = MessageDigest.getInstance("SHA-256");
            byte[] hash = md.digest(password.getBytes());
            return Base64.getEncoder().encodeToString(hash);
        } catch (NoSuchAlgorithmException e) {
            System.err.println("Hashing algorithm not found: " + e.getMessage());
            return password;
        }
    }

    // -------------------------
    // Authentication Dialog
    // -------------------------
    private void showAuthDialog() {
        JDialog authDlg = new JDialog((Frame) null, "Employee Payroll - Login / Signup", true);
        authDlg.setDefaultCloseOperation(JDialog.DISPOSE_ON_CLOSE);
        authDlg.setSize(750, 450);
        authDlg.setLocationRelativeTo(null);
        authDlg.setLayout(new BorderLayout());

        // Left branding panel
        JPanel left = new JPanel();
        left.setBackground(NAV_BG);
        left.setLayout(new GridBagLayout());
        JLabel brand = new JLabel("<html><div style='color:white; font-size:22px;'>Payroll Manager</div>"
                + "<div style='color:#bcd2ff; font-size:13px;'>Enhanced Security & Features</div></html>");
        brand.setFont(TITLE_FONT);
        left.add(brand);
        left.setPreferredSize(new Dimension(280, 0));
        authDlg.add(left, BorderLayout.WEST);

        // Right: tabs
        JTabbedPane tabs = new JTabbedPane();
        tabs.setFont(NORMAL_FONT);

        // LOGIN PANEL
        JPanel loginPanel = new JPanel(new GridBagLayout());
        loginPanel.setBackground(CONTENT_BG);
        loginPanel.setBorder(new EmptyBorder(20, 20, 20, 20));
        GridBagConstraints c = new GridBagConstraints();
        c.insets = new Insets(8, 8, 8, 8);
        c.anchor = GridBagConstraints.WEST;

        JLabel liUser = new JLabel("Username:");
        liUser.setFont(NORMAL_FONT);
        c.gridx = 0; c.gridy = 0;
        loginPanel.add(liUser, c);

        JTextField tfLoginUser = new JTextField(18);
        tfLoginUser.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = 0;
        loginPanel.add(tfLoginUser, c);

        JLabel liPass = new JLabel("Password:");
        liPass.setFont(NORMAL_FONT);
        c.gridx = 0; c.gridy = 1;
        loginPanel.add(liPass, c);

        JPasswordField pfLoginPass = new JPasswordField(18);
        pfLoginPass.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = 1;
        loginPanel.add(pfLoginPass, c);

        JButton btnLogin = createPrimaryButton("Login");
        c.gridx = 1; c.gridy = 2; c.anchor = GridBagConstraints.EAST;
        loginPanel.add(btnLogin, c);

        JLabel loginMsg = new JLabel(" ");
        loginMsg.setForeground(ERROR_COLOR);
        loginMsg.setFont(NORMAL_FONT);
        c.gridx = 0; c.gridy = 3; c.gridwidth = 2;
        loginPanel.add(loginMsg, c);

        tabs.addTab("Login", loginPanel);

        // SIGNUP PANEL
        JPanel signupPanel = new JPanel(new GridBagLayout());
        signupPanel.setBackground(CONTENT_BG);
        signupPanel.setBorder(new EmptyBorder(20, 20, 20, 20));
        GridBagConstraints s = new GridBagConstraints();
        s.insets = new Insets(8, 8, 8, 8);
        s.anchor = GridBagConstraints.WEST;

        JLabel suUser = new JLabel("Username:");
        suUser.setFont(NORMAL_FONT);
        s.gridx = 0; s.gridy = 0;
        signupPanel.add(suUser, s);

        JTextField tfSignUser = new JTextField(18);
        tfSignUser.setFont(NORMAL_FONT);
        s.gridx = 1; s.gridy = 0;
        signupPanel.add(tfSignUser, s);

        JLabel suName = new JLabel("Full name:");
        suName.setFont(NORMAL_FONT);
        s.gridx = 0; s.gridy = 1;
        signupPanel.add(suName, s);

        JTextField tfSignName = new JTextField(18);
        tfSignName.setFont(NORMAL_FONT);
        s.gridx = 1; s.gridy = 1;
        signupPanel.add(tfSignName, s);

        JLabel suPass = new JLabel("Password:");
        suPass.setFont(NORMAL_FONT);
        s.gridx = 0; s.gridy = 2;
        signupPanel.add(suPass, s);

        JPasswordField pfSignPass = new JPasswordField(18);
        pfSignPass.setFont(NORMAL_FONT);
        s.gridx = 1; s.gridy = 2;
        signupPanel.add(pfSignPass, s);

        JLabel suPassConfirm = new JLabel("Confirm Password:");
        suPassConfirm.setFont(NORMAL_FONT);
        s.gridx = 0; s.gridy = 3;
        signupPanel.add(suPassConfirm, s);

        JPasswordField pfSignPassConfirm = new JPasswordField(18);
        pfSignPassConfirm.setFont(NORMAL_FONT);
        s.gridx = 1; s.gridy = 3;
        signupPanel.add(pfSignPassConfirm, s);

        JButton btnSignup = createPrimaryButton("Create Account");
        s.gridx = 1; s.gridy = 4; s.anchor = GridBagConstraints.EAST;
        signupPanel.add(btnSignup, s);

        JLabel signMsg = new JLabel(" ");
        signMsg.setForeground(SUCCESS_COLOR);
        signMsg.setFont(NORMAL_FONT);
        s.gridx = 0; s.gridy = 5; s.gridwidth = 2;
        signupPanel.add(signMsg, s);

        tabs.addTab("Signup", signupPanel);

        authDlg.add(tabs, BorderLayout.CENTER);

        // Button actions
        btnSignup.addActionListener(e -> {
            String username = tfSignUser.getText().trim();
            String fullname = tfSignName.getText().trim();
            String pass = String.valueOf(pfSignPass.getPassword());
            String passConfirm = String.valueOf(pfSignPassConfirm.getPassword());

            if (username.isEmpty() || pass.isEmpty() || fullname.isEmpty()) {
                signMsg.setForeground(ERROR_COLOR);
                signMsg.setText("Please fill all fields.");
                return;
            }
            if (username.length() < 3) {
                signMsg.setForeground(ERROR_COLOR);
                signMsg.setText("Username must be at least 3 characters.");
                return;
            }
            if (pass.length() < 6) {
                signMsg.setForeground(ERROR_COLOR);
                signMsg.setText("Password must be at least 6 characters.");
                return;
            }
            if (!pass.equals(passConfirm)) {
                signMsg.setForeground(ERROR_COLOR);
                signMsg.setText("Passwords do not match.");
                return;
            }
            if (userExists(username)) {
                signMsg.setForeground(ERROR_COLOR);
                signMsg.setText("Username already exists. Choose another.");
                return;
            }

            String hashedPass = hashPassword(pass);
            User u = new User(username, hashedPass, fullname);
            users.add(u);
            writeData(users, USERS_FILE);
            signMsg.setForeground(SUCCESS_COLOR);
            signMsg.setText("Account created successfully! You can login now.");

            tfSignUser.setText("");
            pfSignPass.setText("");
            pfSignPassConfirm.setText("");
            tfSignName.setText("");
        });

        btnLogin.addActionListener(e -> {
            String username = tfLoginUser.getText().trim();
            String pass = String.valueOf(pfLoginPass.getPassword());
            if (username.isEmpty() || pass.isEmpty()) {
                loginMsg.setText("Enter username and password.");
                return;
            }
            String hashedPass = hashPassword(pass);
            User u = authenticate(username, hashedPass);
            if (u == null) {
                loginMsg.setText("Invalid credentials.");
                return;
            }
            currentUser = u;
            authDlg.dispose();
            SwingUtilities.invokeLater(() -> createAndShowGUI());
        });

        pfLoginPass.addActionListener(e -> btnLogin.doClick());
        pfSignPassConfirm.addActionListener(e -> btnSignup.doClick());

        authDlg.setVisible(true);
    }

    // -------------------------
    // Main GUI
    // -------------------------
    private void createAndShowGUI() {
        setTitle("Employee Payroll System - " + currentUser.getFullName());
        setSize(1200, 750);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null);

        JPanel root = new JPanel(new BorderLayout());
        root.setBackground(CONTENT_BG);
        getContentPane().add(root);

        JPanel leftNav = createLeftNav();
        root.add(leftNav, BorderLayout.WEST);

        contentCard = new CardLayout();
        contentPanel = new JPanel(contentCard);
        contentPanel.setBackground(CONTENT_BG);
        contentPanel.add(createDashboardPanel(), "dashboard");
        contentPanel.add(createAddEmployeePanel(), "add_employee");
        contentPanel.add(createEmployeeListPanel(), "employee_list");
        contentPanel.add(createPayrollPanel(), "payroll");
        root.add(contentPanel, BorderLayout.CENTER);

        setVisible(true);
        contentCard.show(contentPanel, "dashboard");
    }

    // Left navigation panel
    private JPanel createLeftNav() {
        JPanel nav = new JPanel();
        nav.setBackground(NAV_BG);
        nav.setPreferredSize(new Dimension(240, 0));
        nav.setLayout(new BorderLayout());

        JPanel top = new JPanel(new BorderLayout());
        top.setOpaque(false);
        top.setBorder(new EmptyBorder(18, 12, 18, 12));
        JLabel brand = new JLabel("Payroll Manager");
        brand.setForeground(Color.WHITE);
        brand.setFont(TITLE_FONT);
        top.add(brand, BorderLayout.NORTH);

        lblWelcomeName = new JLabel("<html><span style='color:#bcd2ff;'>Welcome</span><br>" + currentUser.getFullName() + "</html>");
        lblWelcomeName.setForeground(new Color(180, 200, 255));
        lblWelcomeName.setFont(NORMAL_FONT);
        lblWelcomeName.setBorder(new EmptyBorder(12, 0, 0, 0));
        top.add(lblWelcomeName, BorderLayout.SOUTH);

        nav.add(top, BorderLayout.NORTH);

        JPanel menu = new JPanel();
        menu.setOpaque(false);
        menu.setLayout(new GridLayout(0, 1, 0, 6));
        menu.setBorder(new EmptyBorder(12, 12, 12, 12));

        String[] btns = {"Dashboard", "Add Employee", "Employee List", "Payroll", "Logout"};
        for (String b : btns) {
            JButton btn = makeNavButton(b);
            menu.add(btn);

            btn.addActionListener(e -> {
                switch (b) {
                    case "Dashboard":
                        refreshDashboard();
                        contentCard.show(contentPanel, "dashboard");
                        break;
                    case "Add Employee":
                        contentCard.show(contentPanel, "add_employee");
                        break;
                    case "Employee List":
                        refreshEmployeeTable();
                        contentCard.show(contentPanel, "employee_list");
                        break;
                    case "Payroll":
                        refreshPayrollPanel();
                        contentCard.show(contentPanel, "payroll");
                        break;
                    case "Logout":
                        int res = JOptionPane.showConfirmDialog(this, "Are you sure you want to logout?", "Confirm Logout", JOptionPane.YES_NO_OPTION);
                        if (res == JOptionPane.YES_OPTION) {
                            dispose();
                            currentUser = null;
                            new EmployeePayrollSystem();
                        }
                        break;
                }
            });
        }

        nav.add(menu, BorderLayout.CENTER);

        JLabel footer = new JLabel("<html>v2.0 Enhanced<br>Secure Storage</html>");
        footer.setForeground(new Color(170, 190, 255));
        footer.setFont(new Font("Segoe UI", Font.PLAIN, 11));
        footer.setBorder(new EmptyBorder(12, 12, 12, 12));
        nav.add(footer, BorderLayout.SOUTH);

        return nav;
    }

    private JButton makeNavButton(String text) {
        JButton btn = new JButton(text);
        btn.setFont(MENU_FONT);
        btn.setFocusPainted(false);
        btn.setBorderPainted(false);
        btn.setContentAreaFilled(true);
        btn.setOpaque(true);
        btn.setBackground(NAV_BUTTON_BG);
        btn.setForeground(Color.WHITE);
        btn.setBorder(BorderFactory.createEmptyBorder(12, 14, 12, 14));
        btn.setHorizontalAlignment(SwingConstants.LEFT);
        btn.setCursor(new Cursor(Cursor.HAND_CURSOR));

        btn.addMouseListener(new MouseAdapter() {
            public void mouseEntered(MouseEvent e) {
                btn.setBackground(NAV_BUTTON_HOVER);
            }
            public void mouseExited(MouseEvent e) {
                btn.setBackground(NAV_BUTTON_BG);
            }
        });
        return btn;
    }

    // Reusable button creators for consistency
    private JButton createPrimaryButton(String text) {
        JButton btn = new JButton(text);
        btn.setFont(MENU_FONT);
        btn.setBackground(BUTTON_PRIMARY);
        btn.setForeground(BUTTON_TEXT);
        btn.setFocusPainted(false);
        btn.setBorderPainted(false);
        btn.setOpaque(true);
        btn.setCursor(new Cursor(Cursor.HAND_CURSOR));
        btn.setPreferredSize(new Dimension(150, 35));
        return btn;
    }

    private JButton createSecondaryButton(String text) {
        JButton btn = new JButton(text);
        btn.setFont(NORMAL_FONT);
        btn.setBackground(BUTTON_SECONDARY);
        btn.setForeground(BUTTON_TEXT);
        btn.setFocusPainted(false);
        btn.setBorderPainted(false);
        btn.setOpaque(true);
        btn.setCursor(new Cursor(Cursor.HAND_CURSOR));
        return btn;
    }

    private JButton createDefaultButton(String text) {
        JButton btn = new JButton(text);
        btn.setFont(NORMAL_FONT);
        btn.setBackground(new Color(240, 240, 240));
        btn.setForeground(Color.BLACK);
        btn.setFocusPainted(false);
        btn.setCursor(new Cursor(Cursor.HAND_CURSOR));
        return btn;
    }

    // -------------------------
    // Dashboard Panel
    // -------------------------
    private JTable dashboardTable;
    private DefaultTableModel dashboardTableModel;
    private JLabel lblTotalEmployees;
    private JLabel lblTotalPayroll;

    private JPanel createDashboardPanel() {
        JPanel p = new JPanel(new BorderLayout());
        p.setBackground(CONTENT_BG);
        p.setBorder(new EmptyBorder(24, 24, 24, 24));

        JLabel title = new JLabel("Dashboard");
        title.setFont(TITLE_FONT);
        title.setForeground(Color.BLACK);
        p.add(title, BorderLayout.NORTH);

        JPanel center = new JPanel(new GridLayout(1, 2, 18, 18));
        center.setOpaque(false);
        center.setBorder(new EmptyBorder(20, 0, 0, 0));

        // Left card: Summary
        JPanel summary = new JPanel();
        summary.setBackground(new Color(250, 250, 255));
        summary.setBorder(BorderFactory.createCompoundBorder(
                BorderFactory.createLineBorder(new Color(220, 220, 230)),
                new EmptyBorder(16, 16, 16, 16)));
        summary.setLayout(new BoxLayout(summary, BoxLayout.Y_AXIS));

        JLabel summaryTitle = new JLabel("Summary");
        summaryTitle.setFont(new Font("Segoe UI", Font.BOLD, 16));
        summaryTitle.setForeground(Color.BLACK);
        summary.add(summaryTitle);
        summary.add(Box.createVerticalStrut(12));

        JLabel loggedLabel = new JLabel("Logged in as:");
        loggedLabel.setForeground(Color.BLACK);
        summary.add(loggedLabel);

        JLabel name = new JLabel(currentUser.getFullName());
        name.setFont(new Font("Segoe UI", Font.BOLD, 16));
        name.setForeground(Color.BLACK);
        name.setBorder(new EmptyBorder(4, 0, 12, 0));
        summary.add(name);

        lblTotalEmployees = new JLabel("Total employees: " + employees.size());
        lblTotalEmployees.setFont(NORMAL_FONT);
        lblTotalEmployees.setForeground(Color.BLACK);
        summary.add(lblTotalEmployees);
        summary.add(Box.createVerticalStrut(6));

        double totalPayroll = employees.stream().mapToDouble(Employee::computeNetPay).sum();
        lblTotalPayroll = new JLabel(String.format("Total Payroll: ₹ %.2f", totalPayroll));
        lblTotalPayroll.setFont(NORMAL_FONT);
        lblTotalPayroll.setForeground(Color.BLACK);
        summary.add(lblTotalPayroll);
        summary.add(Box.createVerticalStrut(12));

        JLabel tip = new JLabel("<html><i>Tip:</i> Use Add Employee to create new records and Payroll to view detailed calculations.</html>");
        tip.setFont(new Font("Segoe UI", Font.ITALIC, 12));
        tip.setForeground(new Color(100, 100, 100));
        summary.add(tip);

        // Right card: Recent employees
        JPanel recent = new JPanel();
        recent.setBackground(new Color(250, 250, 255));
        recent.setBorder(BorderFactory.createCompoundBorder(
                BorderFactory.createLineBorder(new Color(220, 220, 230)),
                new EmptyBorder(16, 16, 16, 16)));
        recent.setLayout(new BorderLayout());

        JLabel recentTitle = new JLabel("Recent Employees");
        recentTitle.setFont(new Font("Segoe UI", Font.BOLD, 16));
        recentTitle.setForeground(Color.BLACK);
        recent.add(recentTitle, BorderLayout.NORTH);

        String[] cols = {"ID", "Name", "Department", "Net Pay"};
        dashboardTableModel = new DefaultTableModel(cols, 0) {
            public boolean isCellEditable(int r, int c) { return false; }
        };
        dashboardTable = new JTable(dashboardTableModel);
        dashboardTable.setRowHeight(28);
        dashboardTable.setFont(NORMAL_FONT);
        dashboardTable.getTableHeader().setFont(new Font("Segoe UI", Font.BOLD, 12));
        dashboardTable.getTableHeader().setBackground(new Color(230, 230, 240));
        dashboardTable.getTableHeader().setForeground(Color.BLACK);
        JScrollPane sp = new JScrollPane(dashboardTable);
        sp.setBorder(new EmptyBorder(10, 0, 0, 0));
        recent.add(sp, BorderLayout.CENTER);

        refreshDashboard();

        center.add(summary);
        center.add(recent);

        p.add(center, BorderLayout.CENTER);
        return p;
    }

    private void refreshDashboard() {
        if (dashboardTableModel == null) return;

        dashboardTableModel.setRowCount(0);
        int count = 0;
        for (int i = employees.size() - 1; i >= 0 && count < 5; i--, count++) {
            Employee emp = employees.get(i);
            dashboardTableModel.addRow(new Object[]{
                    emp.getEmpId(),
                    emp.getName(),
                    emp.getDepartment() != null ? emp.getDepartment() : "N/A",
                    String.format("₹ %.2f", emp.computeNetPay())
            });
        }

        if (lblTotalEmployees != null) {
            lblTotalEmployees.setText("Total employees: " + employees.size());
        }
        if (lblTotalPayroll != null) {
            double totalPayroll = employees.stream().mapToDouble(Employee::computeNetPay).sum();
            lblTotalPayroll.setText(String.format("Total Payroll: ₹ %.2f", totalPayroll));
        }
    }

    // -------------------------
    // Add Employee Panel
    // -------------------------
    private JPanel createAddEmployeePanel() {
        JPanel p = new JPanel(new BorderLayout());
        p.setBackground(CONTENT_BG);
        p.setBorder(new EmptyBorder(24, 24, 24, 24));

        JLabel title = new JLabel("Add New Employee");
        title.setFont(TITLE_FONT);
        title.setForeground(Color.BLACK);
        p.add(title, BorderLayout.NORTH);

        JPanel form = new JPanel(new GridBagLayout());
        form.setBackground(CONTENT_BG);
        form.setBorder(new EmptyBorder(20, 0, 12, 0));
        GridBagConstraints c = new GridBagConstraints();
        c.insets = new Insets(8, 8, 8, 8);
        c.fill = GridBagConstraints.HORIZONTAL;

        int row = 0;

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Employee ID: *"), c);
        JTextField tfId = new JTextField(15);
        tfId.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfId, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Full Name: *"), c);
        JTextField tfName = new JTextField(20);
        tfName.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfName, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Department:"), c);
        JTextField tfDept = new JTextField(15);
        tfDept.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfDept, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Position:"), c);
        JTextField tfPos = new JTextField(15);
        tfPos.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfPos, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Basic Salary: *"), c);
        JTextField tfBasic = new JTextField(10);
        tfBasic.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfBasic, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Allowances:"), c);
        JTextField tfAllow = new JTextField(10);
        tfAllow.setFont(NORMAL_FONT);
        tfAllow.setText("0");
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfAllow, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Deductions:"), c);
        JTextField tfDed = new JTextField(10);
        tfDed.setFont(NORMAL_FONT);
        tfDed.setText("0");
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfDed, c);

        JLabel msg = new JLabel(" ");
        msg.setFont(NORMAL_FONT);
        c.gridx = 0; c.gridy = row; c.gridwidth = 2;
        form.add(msg, c);

        JPanel btnPanel = new JPanel(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        btnPanel.setOpaque(false);

        JButton btnClear = createDefaultButton("Clear");
        JButton btnAdd = createPrimaryButton("Add Employee");

        btnPanel.add(btnClear);
        btnPanel.add(btnAdd);

        c.gridx = 1; c.gridy = ++row; c.gridwidth = 1; c.anchor = GridBagConstraints.EAST;
        form.add(btnPanel, c);

        p.add(form, BorderLayout.NORTH);

        btnClear.addActionListener(e -> {
            tfId.setText("");
            tfName.setText("");
            tfDept.setText("");
            tfPos.setText("");
            tfBasic.setText("");
            tfAllow.setText("0");
            tfDed.setText("0");
            msg.setText(" ");
        });

        btnAdd.addActionListener(e -> {
            try {
                String id = tfId.getText().trim();
                String name = tfName.getText().trim();
                String dept = tfDept.getText().trim();
                String pos = tfPos.getText().trim();
                String basicS = tfBasic.getText().trim();
                String allowS = tfAllow.getText().trim();
                String dedS = tfDed.getText().trim();

                if (id.isEmpty() || name.isEmpty() || basicS.isEmpty()) {
                    msg.setForeground(ERROR_COLOR);
                    msg.setText("* fields are required.");
                    return;
                }

                for (Employee emp : employees) {
                    if (emp.getEmpId().equalsIgnoreCase(id)) {
                        msg.setForeground(ERROR_COLOR);
                        msg.setText("Employee ID already exists.");
                        return;
                    }
                }

                double basic = Double.parseDouble(basicS);
                double allow = allowS.isEmpty() ? 0 : Double.parseDouble(allowS);
                double ded = dedS.isEmpty() ? 0 : Double.parseDouble(dedS);

                if (basic < 0 || allow < 0 || ded < 0) {
                    msg.setForeground(ERROR_COLOR);
                    msg.setText("Salary values cannot be negative.");
                    return;
                }

                if (ded > (basic + allow)) {
                    msg.setForeground(ERROR_COLOR);
                    msg.setText("Deductions cannot exceed total salary.");
                    return;
                }

                Employee emp = new Employee(id, name, basic, allow, ded);
                if (!dept.isEmpty()) emp.setDepartment(dept);
                if (!pos.isEmpty()) emp.setPosition(pos);

                employees.add(emp);
                writeData(employees, EMPLOYEES_FILE);

                msg.setForeground(SUCCESS_COLOR);
                msg.setText("Employee added successfully!");

                tfId.setText("");
                tfName.setText("");
                tfDept.setText("");
                tfPos.setText("");
                tfBasic.setText("");
                tfAllow.setText("0");
                tfDed.setText("0");

            } catch (NumberFormatException ex) {
                msg.setForeground(ERROR_COLOR);
                msg.setText("Enter valid numeric values for salary fields.");
            } catch (Exception ex) {
                msg.setForeground(ERROR_COLOR);
                msg.setText("Error: " + ex.getMessage());
            }
        });

        return p;
    }

    private JLabel createLabel(String text) {
        JLabel lbl = new JLabel(text);
        lbl.setFont(NORMAL_FONT);
        lbl.setForeground(Color.BLACK);
        return lbl;
    }

    // -------------------------
    // Employee List Panel
    // -------------------------
    private JTable empTable;
    private DefaultTableModel empTableModel;
    private JTextField tfSearch;

    private JPanel createEmployeeListPanel() {
        JPanel p = new JPanel(new BorderLayout());
        p.setBackground(CONTENT_BG);
        p.setBorder(new EmptyBorder(24, 24, 24, 24));

        JPanel topPanel = new JPanel(new BorderLayout());
        topPanel.setOpaque(false);

        JLabel title = new JLabel("Employee List");
        title.setFont(TITLE_FONT);
        title.setForeground(Color.BLACK);
        topPanel.add(title, BorderLayout.WEST);

        JPanel searchPanel = new JPanel(new FlowLayout(FlowLayout.RIGHT));
        searchPanel.setOpaque(false);
        JLabel lblSearch = new JLabel("Search:");
        lblSearch.setFont(NORMAL_FONT);
        lblSearch.setForeground(Color.BLACK);
        searchPanel.add(lblSearch);

        tfSearch = new JTextField(20);
        tfSearch.setFont(NORMAL_FONT);
        searchPanel.add(tfSearch);

        topPanel.add(searchPanel, BorderLayout.EAST);
        p.add(topPanel, BorderLayout.NORTH);

        String[] cols = {"ID", "Name", "Department", "Position", "Basic", "Allowances", "Deductions", "Net Pay"};
        empTableModel = new DefaultTableModel(cols, 0) {
            public boolean isCellEditable(int r, int c) { return false; }
        };
        empTable = new JTable(empTableModel);
        empTable.setRowHeight(28);
        empTable.setFont(NORMAL_FONT);
        empTable.getTableHeader().setFont(new Font("Segoe UI", Font.BOLD, 12));
        empTable.getTableHeader().setBackground(new Color(230, 230, 240));
        empTable.getTableHeader().setForeground(Color.BLACK);
        empTable.setSelectionMode(ListSelectionModel.SINGLE_SELECTION);

        refreshEmployeeTable();

        JScrollPane sp = new JScrollPane(empTable);
        sp.setBorder(new EmptyBorder(15, 0, 15, 0));
        p.add(sp, BorderLayout.CENTER);

        JPanel actions = new JPanel(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        actions.setOpaque(false);

        JButton btnEdit = createSecondaryButton("Edit Selected");
        JButton btnDelete = createSecondaryButton("Delete Selected");
        JButton btnExport = createPrimaryButton("Export CSV");

        actions.add(btnEdit);
        actions.add(btnDelete);
        actions.add(btnExport);
        p.add(actions, BorderLayout.SOUTH);

        tfSearch.addKeyListener(new KeyAdapter() {
            public void keyReleased(KeyEvent e) {
                filterEmployeeTable(tfSearch.getText().trim());
            }
        });

        btnEdit.addActionListener(e -> {
            int sel = empTable.getSelectedRow();
            if (sel == -1) {
                JOptionPane.showMessageDialog(this, "Please select an employee to edit.", "No Selection", JOptionPane.WARNING_MESSAGE);
                return;
            }
            String empId = (String) empTableModel.getValueAt(sel, 0);
            Employee emp = findEmployeeById(empId);
            if (emp != null) {
                showEditEmployeeDialog(emp);
            }
        });

        btnDelete.addActionListener(e -> {
            int sel = empTable.getSelectedRow();
            if (sel == -1) {
                JOptionPane.showMessageDialog(this, "Please select an employee to delete.", "No Selection", JOptionPane.WARNING_MESSAGE);
                return;
            }
            String empId = (String) empTableModel.getValueAt(sel, 0);
            int confirm = JOptionPane.showConfirmDialog(this,
                    "Are you sure you want to delete employee " + empId + "?",
                    "Confirm Delete",
                    JOptionPane.YES_NO_OPTION,
                    JOptionPane.WARNING_MESSAGE);
            if (confirm == JOptionPane.YES_OPTION) {
                employees.removeIf(emp -> emp.getEmpId().equals(empId));
                writeData(employees, EMPLOYEES_FILE);
                refreshEmployeeTable();
                JOptionPane.showMessageDialog(this, "Employee deleted successfully.", "Success", JOptionPane.INFORMATION_MESSAGE);
            }
        });

        btnExport.addActionListener(e -> {
            if (employees.isEmpty()) {
                JOptionPane.showMessageDialog(this, "No employees to export.", "Empty List", JOptionPane.INFORMATION_MESSAGE);
                return;
            }
            JFileChooser fc = new JFileChooser();
            fc.setDialogTitle("Save employees as CSV");
            fc.setSelectedFile(new File("employees.csv"));
            int res = fc.showSaveDialog(this);
            if (res == JFileChooser.APPROVE_OPTION) {
                File f = fc.getSelectedFile();
                if (!f.getName().toLowerCase().endsWith(".csv")) {
                    f = new File(f.getParentFile(), f.getName() + ".csv");
                }
                try (PrintWriter pw = new PrintWriter(f)) {
                    pw.println("EmployeeID,FullName,Department,Position,Basic,Allowances,Deductions,NetPay,HireDate");
                    for (Employee emp : employees) {
                        pw.printf("%s,%s,%s,%s,%.2f,%.2f,%.2f,%.2f,%s%n",
                                emp.getEmpId(),
                                emp.getName(),
                                emp.getDepartment() != null ? emp.getDepartment() : "",
                                emp.getPosition() != null ? emp.getPosition() : "",
                                emp.getBasic(),
                                emp.getAllowances(),
                                emp.getDeductions(),
                                emp.computeNetPay(),
                                emp.getHireDate() != null ? emp.getHireDate() : "");
                    }
                    JOptionPane.showMessageDialog(this, "Exported successfully to:\n" + f.getAbsolutePath(), "Success", JOptionPane.INFORMATION_MESSAGE);
                } catch (Exception ex) {
                    JOptionPane.showMessageDialog(this, "Failed to export: " + ex.getMessage(), "Error", JOptionPane.ERROR_MESSAGE);
                }
            }
        });

        return p;
    }

    private void refreshEmployeeTable() {
        if (empTableModel == null) return;
        empTableModel.setRowCount(0);
        for (Employee emp : employees) {
            empTableModel.addRow(new Object[]{
                    emp.getEmpId(),
                    emp.getName(),
                    emp.getDepartment() != null ? emp.getDepartment() : "N/A",
                    emp.getPosition() != null ? emp.getPosition() : "N/A",
                    String.format("%.2f", emp.getBasic()),
                    String.format("%.2f", emp.getAllowances()),
                    String.format("%.2f", emp.getDeductions()),
                    String.format("%.2f", emp.computeNetPay())
            });
        }
    }

    private void filterEmployeeTable(String searchText) {
        if (empTableModel == null) return;
        empTableModel.setRowCount(0);
        String search = searchText.toLowerCase();

        for (Employee emp : employees) {
            if (emp.getEmpId().toLowerCase().contains(search) ||
                    emp.getName().toLowerCase().contains(search) ||
                    (emp.getDepartment() != null && emp.getDepartment().toLowerCase().contains(search)) ||
                    (emp.getPosition() != null && emp.getPosition().toLowerCase().contains(search))) {

                empTableModel.addRow(new Object[]{
                        emp.getEmpId(),
                        emp.getName(),
                        emp.getDepartment() != null ? emp.getDepartment() : "N/A",
                        emp.getPosition() != null ? emp.getPosition() : "N/A",
                        String.format("%.2f", emp.getBasic()),
                        String.format("%.2f", emp.getAllowances()),
                        String.format("%.2f", emp.getDeductions()),
                        String.format("%.2f", emp.computeNetPay())
                });
            }
        }
    }

    private Employee findEmployeeById(String empId) {
        for (Employee emp : employees) {
            if (emp.getEmpId().equals(empId)) {
                return emp;
            }
        }
        return null;
    }

    private void showEditEmployeeDialog(Employee emp) {
        JDialog editDlg = new JDialog(this, "Edit Employee", true);
        editDlg.setSize(550, 550);
        editDlg.setLocationRelativeTo(this);
        editDlg.setLayout(new BorderLayout());

        JPanel form = new JPanel(new GridBagLayout());
        form.setBackground(CONTENT_BG);
        form.setBorder(new EmptyBorder(20, 20, 20, 20));
        GridBagConstraints c = new GridBagConstraints();
        c.insets = new Insets(8, 8, 8, 8);
        c.fill = GridBagConstraints.HORIZONTAL;

        int row = 0;

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Employee ID:"), c);
        JTextField tfId = new JTextField(emp.getEmpId(), 15);
        tfId.setFont(NORMAL_FONT);
        tfId.setEditable(false);
        tfId.setBackground(new Color(240, 240, 240));
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfId, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Full Name: *"), c);
        JTextField tfName = new JTextField(emp.getName(), 20);
        tfName.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfName, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Department:"), c);
        JTextField tfDept = new JTextField(emp.getDepartment() != null ? emp.getDepartment() : "", 15);
        tfDept.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfDept, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Position:"), c);
        JTextField tfPos = new JTextField(emp.getPosition() != null ? emp.getPosition() : "", 15);
        tfPos.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfPos, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Basic Salary: *"), c);
        JTextField tfBasic = new JTextField(String.format("%.2f", emp.getBasic()), 10);
        tfBasic.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfBasic, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Allowances:"), c);
        JTextField tfAllow = new JTextField(String.format("%.2f", emp.getAllowances()), 10);
        tfAllow.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfAllow, c);

        c.gridx = 0; c.gridy = row; c.weightx = 0.3;
        form.add(createLabel("Deductions:"), c);
        JTextField tfDed = new JTextField(String.format("%.2f", emp.getDeductions()), 10);
        tfDed.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = row++; c.weightx = 0.7;
        form.add(tfDed, c);

        JLabel msg = new JLabel(" ");
        msg.setFont(NORMAL_FONT);
        c.gridx = 0; c.gridy = row; c.gridwidth = 2;
        form.add(msg, c);

        JPanel btnPanel = new JPanel(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        btnPanel.setOpaque(false);

        JButton btnCancel = createDefaultButton("Cancel");
        JButton btnSave = createPrimaryButton("Save Changes");

        btnPanel.add(btnCancel);
        btnPanel.add(btnSave);

        c.gridx = 0; c.gridy = ++row; c.gridwidth = 2;
        form.add(btnPanel, c);

        editDlg.add(form, BorderLayout.CENTER);

        btnCancel.addActionListener(e -> editDlg.dispose());

        btnSave.addActionListener(e -> {
            try {
                String name = tfName.getText().trim();
                String dept = tfDept.getText().trim();
                String pos = tfPos.getText().trim();
                String basicS = tfBasic.getText().trim();
                String allowS = tfAllow.getText().trim();
                String dedS = tfDed.getText().trim();

                if (name.isEmpty() || basicS.isEmpty()) {
                    msg.setForeground(ERROR_COLOR);
                    msg.setText("* fields are required.");
                    return;
                }

                double basic = Double.parseDouble(basicS);
                double allow = allowS.isEmpty() ? 0 : Double.parseDouble(allowS);
                double ded = dedS.isEmpty() ? 0 : Double.parseDouble(dedS);

                if (basic < 0 || allow < 0 || ded < 0) {
                    msg.setForeground(ERROR_COLOR);
                    msg.setText("Salary values cannot be negative.");
                    return;
                }

                if (ded > (basic + allow)) {
                    msg.setForeground(ERROR_COLOR);
                    msg.setText("Deductions cannot exceed total salary.");
                    return;
                }

                emp.setName(name);
                emp.setDepartment(dept.isEmpty() ? null : dept);
                emp.setPosition(pos.isEmpty() ? null : pos);
                emp.setBasic(basic);
                emp.setAllowances(allow);
                emp.setDeductions(ded);

                writeData(employees, EMPLOYEES_FILE);
                refreshEmployeeTable();

                JOptionPane.showMessageDialog(editDlg, "Employee updated successfully!", "Success", JOptionPane.INFORMATION_MESSAGE);
                editDlg.dispose();

            } catch (NumberFormatException ex) {
                msg.setForeground(ERROR_COLOR);
                msg.setText("Enter valid numeric values.");
            } catch (Exception ex) {
                msg.setForeground(ERROR_COLOR);
                msg.setText("Error: " + ex.getMessage());
            }
        });

        editDlg.setVisible(true);
    }

    // -------------------------
    // Payroll Panel
    // -------------------------
    private JComboBox<String> payrollCombo;

    private JPanel createPayrollPanel() {
        JPanel p = new JPanel(new BorderLayout());
        p.setBackground(CONTENT_BG);
        p.setBorder(new EmptyBorder(24, 24, 24, 24));

        JLabel title = new JLabel("Payroll Calculator");
        title.setFont(TITLE_FONT);
        title.setForeground(Color.BLACK);
        p.add(title, BorderLayout.NORTH);

        JPanel center = new JPanel();
        center.setLayout(new GridBagLayout());
        center.setBackground(CONTENT_BG);
        center.setBorder(new EmptyBorder(20, 0, 0, 0));
        GridBagConstraints c = new GridBagConstraints();
        c.insets = new Insets(10, 10, 10, 10);
        c.fill = GridBagConstraints.HORIZONTAL;

        int r = 0;

        c.gridx = 0; c.gridy = r; c.anchor = GridBagConstraints.WEST; c.weightx = 0;
        center.add(createLabel("Select Employee:"), c);
        payrollCombo = new JComboBox<>();
        payrollCombo.setFont(NORMAL_FONT);
        c.gridx = 1; c.gridy = r++; c.weightx = 1.0;
        center.add(payrollCombo, c);

        c.gridx = 0; c.gridy = r; c.weightx = 0;
        center.add(createLabel("Basic Salary:"), c);
        JTextField tfBasic = new JTextField(12);
        tfBasic.setFont(NORMAL_FONT);
        tfBasic.setEditable(false);
        tfBasic.setBackground(new Color(245, 245, 245));
        c.gridx = 1; c.gridy = r++; c.weightx = 1.0;
        center.add(tfBasic, c);

        c.gridx = 0; c.gridy = r; c.weightx = 0;
        center.add(createLabel("Allowances:"), c);
        JTextField tfAllow = new JTextField(12);
        tfAllow.setFont(NORMAL_FONT);
        tfAllow.setEditable(false);
        tfAllow.setBackground(new Color(245, 245, 245));
        c.gridx = 1; c.gridy = r++; c.weightx = 1.0;
        center.add(tfAllow, c);

        c.gridx = 0; c.gridy = r; c.weightx = 0;
        center.add(createLabel("Gross Pay:"), c);
        JTextField tfGross = new JTextField(12);
        tfGross.setFont(NORMAL_FONT);
        tfGross.setEditable(false);
        tfGross.setBackground(new Color(245, 245, 245));
        c.gridx = 1; c.gridy = r++; c.weightx = 1.0;
        center.add(tfGross, c);

        c.gridx = 0; c.gridy = r; c.weightx = 0;
        center.add(createLabel("Deductions:"), c);
        JTextField tfDed = new JTextField(12);
        tfDed.setFont(NORMAL_FONT);
        tfDed.setEditable(false);
        tfDed.setBackground(new Color(245, 245, 245));
        c.gridx = 1; c.gridy = r++; c.weightx = 1.0;
        center.add(tfDed, c);

        c.gridx = 0; c.gridy = r; c.weightx = 0;
        JLabel lblNet = new JLabel("Net Pay:");
        lblNet.setFont(new Font("Segoe UI", Font.BOLD, 15));
        lblNet.setForeground(Color.BLACK);
        center.add(lblNet, c);
        JTextField tfNet = new JTextField(12);
        tfNet.setFont(new Font("Segoe UI", Font.BOLD, 15));
        tfNet.setEditable(false);
        tfNet.setBackground(new Color(240, 255, 240));
        c.gridx = 1; c.gridy = r++; c.weightx = 1.0;
        center.add(tfNet, c);

        JPanel btnPanel = new JPanel(new FlowLayout(FlowLayout.RIGHT, 10, 0));
        btnPanel.setOpaque(false);

        JButton btnPayslip = createSecondaryButton("Generate Payslip");
        JButton btnCalc = createPrimaryButton("Calculate");

        btnPanel.add(btnPayslip);
        btnPanel.add(btnCalc);

        c.gridx = 0; c.gridy = r++; c.gridwidth = 2; c.anchor = GridBagConstraints.EAST;
        center.add(btnPanel, c);

        p.add(center, BorderLayout.CENTER);

        refreshPayrollPanel();

        payrollCombo.addActionListener(e -> {
            int idx = payrollCombo.getSelectedIndex();
            if (idx >= 0 && idx < employees.size()) {
                Employee emp = employees.get(idx);
                tfBasic.setText(String.format("₹ %.2f", emp.getBasic()));
                tfAllow.setText(String.format("₹ %.2f", emp.getAllowances()));
                tfGross.setText(String.format("₹ %.2f", emp.computeGrossPay()));
                tfDed.setText(String.format("₹ %.2f", emp.getDeductions()));
                tfNet.setText(String.format("₹ %.2f", emp.computeNetPay()));
            } else {
                tfBasic.setText("");
                tfAllow.setText("");
                tfGross.setText("");
                tfDed.setText("");
                tfNet.setText("");
            }
        });

        btnCalc.addActionListener(e -> {
            int idx = payrollCombo.getSelectedIndex();
            if (idx < 0) {
                JOptionPane.showMessageDialog(this, "Please select an employee.", "No Selection", JOptionPane.WARNING_MESSAGE);
                return;
            }
            Employee emp = employees.get(idx);
            String msg = String.format(
                    "Employee: %s\nID: %s\n\nBasic: ₹ %.2f\nAllowances: ₹ %.2f\nGross: ₹ %.2f\nDeductions: ₹ %.2f\n\nNet Pay: ₹ %.2f",
                    emp.getName(), emp.getEmpId(), emp.getBasic(), emp.getAllowances(),
                    emp.computeGrossPay(), emp.getDeductions(), emp.computeNetPay()
            );
            JOptionPane.showMessageDialog(this, msg, "Payroll Calculation", JOptionPane.INFORMATION_MESSAGE);
        });

        btnPayslip.addActionListener(e -> {
            int idx = payrollCombo.getSelectedIndex();
            if (idx < 0) {
                JOptionPane.showMessageDialog(this, "Please select an employee.", "No Selection", JOptionPane.WARNING_MESSAGE);
                return;
            }
            Employee emp = employees.get(idx);
            showPayslipDialog(emp);
        });

        return p;
    }

    private void refreshPayrollPanel() {
        if (payrollCombo == null) return;
        payrollCombo.removeAllItems();
        for (Employee emp : employees) {
            payrollCombo.addItem(emp.getEmpId() + " - " + emp.getName());
        }
        if (payrollCombo.getItemCount() > 0) {
            payrollCombo.setSelectedIndex(0);
        }
    }

    private void showPayslipDialog(Employee emp) {
        JDialog payslipDlg = new JDialog(this, "Payslip - " + emp.getName(), true);
        payslipDlg.setSize(500, 600);
        payslipDlg.setLocationRelativeTo(this);
        payslipDlg.setLayout(new BorderLayout());

        JTextArea textArea = new JTextArea();
        textArea.setFont(new Font("Courier New", Font.PLAIN, 13));
        textArea.setEditable(false);
        textArea.setText(emp.generatePayslip());
        textArea.setMargin(new Insets(15, 15, 15, 15));
        textArea.setBackground(Color.WHITE);
        textArea.setForeground(Color.BLACK);

        JScrollPane sp = new JScrollPane(textArea);
        payslipDlg.add(sp, BorderLayout.CENTER);

        JPanel btnPanel = new JPanel(new FlowLayout(FlowLayout.RIGHT));
        btnPanel.setBackground(CONTENT_BG);
        JButton btnClose = createDefaultButton("Close");
        btnClose.addActionListener(e -> payslipDlg.dispose());
        btnPanel.add(btnClose);
        payslipDlg.add(btnPanel, BorderLayout.SOUTH);

        payslipDlg.setVisible(true);
    }

    // -------------------------
    // Data Utilities
    // -------------------------
    @SuppressWarnings("unchecked")
    private <T> ArrayList<T> readData(String filename) {
        File f = new File(filename);
        if (!f.exists()) return null;
        try (ObjectInputStream ois = new ObjectInputStream(new FileInputStream(f))) {
            Object obj = ois.readObject();
            return (ArrayList<T>) obj;
        } catch (Exception e) {
            System.err.println("Failed to read " + filename + ": " + e.getMessage());
            return new ArrayList<>();
        }
    }

    private <T> void writeData(ArrayList<T> data, String filename) {
        try (ObjectOutputStream oos = new ObjectOutputStream(new FileOutputStream(filename))) {
            oos.writeObject(data);
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Failed to save data: " + e.getMessage(), "Error", JOptionPane.ERROR_MESSAGE);
        }
    }

    private boolean userExists(String username) {
        for (User u : users) {
            if (u.getUsername().equalsIgnoreCase(username)) return true;
        }
        return false;
    }

    private User authenticate(String username, String hashedPassword) {
        for (User u : users) {
            if (u.getUsername().equalsIgnoreCase(username) && u.getPassword().equals(hashedPassword)) {
                return u;
            }
        }
        return null;
    }

    // -------------------------
    // Main Entry Point
    // -------------------------
    public static void main(String[] args) {
        try {
            UIManager.setLookAndFeel(UIManager.getSystemLookAndFeelClassName());
        } catch (Exception ignored) { }

        SwingUtilities.invokeLater(() -> new EmployeePayrollSystem());
    }

    // -------------------------
    // Data Classes
    // -------------------------
    private static class User implements Serializable {
        private static final long serialVersionUID = 2L;
        private String username;
        private String password;
        private String fullName;

        public User(String username, String password, String fullName) {
            this.username = username;
            this.password = password;
            this.fullName = fullName;
        }

        public String getUsername() { return username; }
        public String getPassword() { return password; }
        public String getFullName() { return fullName; }
    }

    private static class Employee implements Serializable {
        private static final long serialVersionUID = 2L;
        private String empId;
        private String name;
        private double basic;
        private double allowances;
        private double deductions;
        private String department;
        private String position;
        private String hireDate;

        public Employee(String empId, String name, double basic, double allowances, double deductions) {
            if (empId == null || empId.trim().isEmpty()) {
                throw new IllegalArgumentException("Employee ID cannot be empty");
            }
            if (name == null || name.trim().isEmpty()) {
                throw new IllegalArgumentException("Name cannot be empty");
            }
            if (basic < 0 || allowances < 0 || deductions < 0) {
                throw new IllegalArgumentException("Salary values cannot be negative");
            }

            this.empId = empId.trim();
            this.name = name.trim();
            this.basic = basic;
            this.allowances = allowances;
            this.deductions = deductions;
            this.hireDate = LocalDate.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd"));
        }

        public String getEmpId() { return empId; }
        public String getName() { return name; }
        public double getBasic() { return basic; }
        public double getAllowances() { return allowances; }
        public double getDeductions() { return deductions; }
        public String getDepartment() { return department; }
        public String getPosition() { return position; }
        public String getHireDate() { return hireDate; }

        public void setName(String name) {
            if (name != null && !name.trim().isEmpty()) {
                this.name = name.trim();
            }
        }

        public void setBasic(double basic) {
            if (basic >= 0) this.basic = basic;
        }

        public void setAllowances(double allowances) {
            if (allowances >= 0) this.allowances = allowances;
        }

        public void setDeductions(double deductions) {
            if (deductions >= 0) this.deductions = deductions;
        }

        public void setPosition(String position) {
            this.position = position;
        }

        public double computeGrossPay() {
            return basic + allowances;
        }

        public double computeNetPay() {
            return basic + allowances - deductions;
        }

        public String generatePayslip() {
            StringBuilder sb = new StringBuilder();
            sb.append("==========================================\n");
            sb.append("           EMPLOYEE PAYSLIP\n");
            sb.append("==========================================\n\n");
            sb.append("Employee ID    : ").append(empId).append("\n");
            sb.append("Name           : ").append(name).append("\n");
            if (department != null) {
                sb.append("Department     : ").append(department).append("\n");
            }
            if (position != null) {
                sb.append("Position       : ").append(position).append("\n");
            }
            sb.append("Hire Date      : ").append(hireDate != null ? hireDate : "N/A").append("\n");
            sb.append("Generated      : ").append(LocalDate.now().format(DateTimeFormatter.ofPattern("yyyy-MM-dd"))).append("\n");
            sb.append("\n------------------------------------------\n");
            sb.append("                EARNINGS\n");
            sb.append("------------------------------------------\n");
            sb.append(String.format("Basic Salary   : ₹ %,12.2f\n", basic));
            sb.append(String.format("Allowances     : ₹ %,12.2f\n", allowances));
            sb.append("------------------------------------------\n");
            sb.append(String.format("Gross Pay      : ₹ %,12.2f\n", computeGrossPay()));
            sb.append("\n------------------------------------------\n");
            sb.append("               DEDUCTIONS\n");
            sb.append("------------------------------------------\n");
            sb.append(String.format("Deductions     : ₹ %,12.2f\n", deductions));
            sb.append("\n==========================================\n");
            sb.append(String.format("NET PAY        : ₹ %,12.2f\n", computeNetPay()));
            sb.append("==========================================\n");
            return sb.toString();
        }

        @Override
        public String toString() {
            return String.format("%s - %s (Net: ₹%.2f)", empId, name, computeNetPay());
        }

        public void setDepartment(String department) {
            this.department = department;
        }
    }
}
