# oopsminiproject
import java.awt.*;
import java.io.*;
import java.nio.charset.StandardCharsets;
import java.util.*;
import java.util.List;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.stream.Collectors;
import javax.swing.*;
import javax.swing.table.DefaultTableModel;

public class DormDesk {

    // ================= CONFIG =================

    static final String WARDEN_PASSWORD = "1234";
    static final String TECHNICIAN_ID = "5678";
    static final String COMPLAINT_FILE = "complaints.txt";
    static final String STUDENT_FILE = "students.txt";

    static final Color DARK_BLUE = new Color(5, 15, 35);
    static final Color NAVY = new Color(10, 30, 65);
    static final Color BLUE = new Color(20, 105, 220);
    static final Color BRIGHT_BLUE = new Color(25, 130, 255);
    static final Color CYAN = new Color(40, 200, 255);
    static final Color LIGHT_PANEL = new Color(235, 244, 255);
    static final Color TEXT = new Color(20, 35, 60);

    static final String[] CATEGORIES = {"Electrical", "Plumbing", "Furniture", "Cleaning",
            "Air Conditioning", "Internet", "Other"};
    static final String[] PRIORITIES = {"Low", "Medium", "High", "Urgent"};

    static final List<Complaint> complaints = new ArrayList<>();
    static final Map<String, String> students = new LinkedHashMap<>(); // studentID -> name
    static JFrame frame;

    public static void main(String[] args) {
        for (String[] r : load(COMPLAINT_FILE, 9)) complaints.add(new Complaint(r));
        for (String[] r : load(STUDENT_FILE, 2)) students.put(r[1], r[0]);
        SwingUtilities.invokeLater(DormDesk::showLoginScreen);
    }

    // ================= LOGIN SCREEN =================

    static void showLoginScreen() {
        if (frame == null) {
            frame = new JFrame("DormDesk - Hostel Maintenance System");
            frame.setSize(1100, 750);
            frame.setMinimumSize(new Dimension(850, 650));
            frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
            frame.setLocationRelativeTo(null);
        }

        JPanel main = new JPanel(new GridBagLayout());
        main.setBackground(DARK_BLUE);

        JPanel box = new JPanel(new GridLayout(0, 1, 10, 10));
        box.setPreferredSize(new Dimension(430, 510));
        box.setBackground(NAVY);
        box.setBorder(BorderFactory.createCompoundBorder(
                BorderFactory.createLineBorder(CYAN, 2),
                BorderFactory.createEmptyBorder(25, 35, 25, 35)));

        JLabel title = label("DORMDESK", CYAN, 34, true);
        title.setHorizontalAlignment(SwingConstants.CENTER);
        JLabel subtitle = label("HOSTEL MAINTENANCE SYSTEM", Color.WHITE, 13, false);
        subtitle.setHorizontalAlignment(SwingConstants.CENTER);

        JTextField nameField = new JTextField();
        JComboBox<String> roleBox = new JComboBox<>(new String[]{"Student", "Warden", "Technician"});
        JLabel idLabel = label("Student ID", Color.WHITE, 14, true);
        JPasswordField idField = new JPasswordField();
        JLabel hint = label("First login registers your Student ID", CYAN, 11, false);
        hint.setHorizontalAlignment(SwingConstants.CENTER);
        JButton loginButton = button("LOGIN");
        JLabel footer = label("Welcome to DormDesk", Color.WHITE, 12, false);
        footer.setHorizontalAlignment(SwingConstants.CENTER);

        for (Component c : new Component[]{title, subtitle,
                label("Full Name", Color.WHITE, 14, true), nameField,
                label("Select Your Role", Color.WHITE, 14, true), roleBox,
                idLabel, idField, hint, loginButton, footer}) {
            box.add(c);
        }
        main.add(box);
        frame.setContentPane(main);

        // Change ID label according to role
        roleBox.addActionListener(e -> {
            String role = (String) roleBox.getSelectedItem();
            idLabel.setText(role.equals("Student") ? "Student ID"
                    : role.equals("Warden") ? "Warden Password" : "Technician ID");
            hint.setText(role.equals("Student") ? "First login registers your Student ID"
                    : role.equals("Warden") ? "Enter the Warden password" : "Enter the Technician ID");
            idField.setText("");
        });

        loginButton.addActionListener(e -> {
            String name = nameField.getText().trim();
            String role = (String) roleBox.getSelectedItem();
            String id = new String(idField.getPassword()).trim();

            if (name.isEmpty() || id.isEmpty()) {
                showMessage("Please enter your name and ID/password.");
            } else if (role.equals("Warden")) {
                if (id.equals(WARDEN_PASSWORD)) showWardenDashboard(name);
                else showMessage("Incorrect Warden password!");
            } else if (role.equals("Technician")) {
                if (id.equals(TECHNICIAN_ID)) showTechnicianDashboard(name);
                else showMessage("Incorrect Technician ID!");
            } else {
                loginStudent(name, id);
            }
        });

        frame.revalidate();
        frame.repaint();
        frame.setVisible(true);
    }

    static void loginStudent(String name, String studentID) {
        String registeredName = students.get(studentID);

        if (registeredName == null) {
            students.put(studentID, name);
            save(STUDENT_FILE, students.entrySet().stream()
                    .map(en -> new String[]{en.getValue(), en.getKey()})
                    .collect(Collectors.toList()));
            showMessage("Student registration successful!\nWelcome, " + name);
            showStudentDashboard(name, studentID);
        } else if (registeredName.equalsIgnoreCase(name)) {
            showStudentDashboard(name, studentID);
        } else {
            showMessage("This Student ID is already registered to another name!");
        }
    }

    // ================= STUDENT DASHBOARD =================

    static void showStudentDashboard(String name, String studentID) {
        JPanel panel = createDashboardPanel("STUDENT DASHBOARD", "Welcome, " + name);

        JTextField roomField = new JTextField();
        JComboBox<String> categoryBox = new JComboBox<>(CATEGORIES);
        JComboBox<String> priorityBox = new JComboBox<>(PRIORITIES);
        JTextArea descriptionArea = new JTextArea(4, 20);
        descriptionArea.setLineWrap(true);
        descriptionArea.setWrapStyleWord(true);

        JPanel form = new JPanel(new GridLayout(0, 2, 12, 12));
        form.setBackground(LIGHT_PANEL);
        form.setBorder(BorderFactory.createEmptyBorder(15, 15, 15, 15));
        form.add(label("Room Number", TEXT, 14, true));
        form.add(roomField);
        form.add(label("Complaint Category", TEXT, 14, true));
        form.add(categoryBox);
        form.add(label("Priority", TEXT, 14, true));
        form.add(priorityBox);
        form.add(label("Description", TEXT, 14, true));
        form.add(new JScrollPane(descriptionArea));

        JButton submitButton = button("SUBMIT COMPLAINT");
        JButton refreshButton = button("REFRESH");
        JButton logoutButton = button("LOGOUT");

        JTable table = createTable("Complaint ID", "Room", "Category", "Priority",
                "Description", "Technician", "Status");
        DefaultTableModel model = (DefaultTableModel) table.getModel();

        Runnable refresh = () -> fill(model,
                c -> c.studentID.equals(studentID) && c.studentName.equalsIgnoreCase(name),
                c -> new Object[]{c.id, c.room, c.category, c.priority, c.description,
                        displayTechnician(c.technician), c.status});

        submitButton.addActionListener(e -> {
            String room = roomField.getText().trim();
            String description = descriptionArea.getText().trim();

            if (room.isEmpty() || description.isEmpty()) {
                showMessage("Please enter the room number and description.");
                return;
            }

            complaints.add(new Complaint(new String[]{
                    UUID.randomUUID().toString().substring(0, 8), name, studentID, room,
                    categoryBox.getSelectedItem().toString(),
                    priorityBox.getSelectedItem().toString(),
                    description, "", "Pending"}));
            saveComplaints();
            showMessage("Your complaint has been submitted successfully!");

            roomField.setText("");
            descriptionArea.setText("");
            refresh.run();
        });
        refreshButton.addActionListener(e -> refresh.run());
        logoutButton.addActionListener(e -> showLoginScreen());

        panel.add(form);
        panel.add(buttonRow(submitButton, refreshButton, logoutButton));
        panel.add(sectionLabel("MY COMPLAINT HISTORY"));
        panel.add(new JScrollPane(table));

        refresh.run();
        setDashboard(panel);
    }

    // ================= WARDEN DASHBOARD =================

    static void showWardenDashboard(String name) {
        JPanel panel = createDashboardPanel("WARDEN DASHBOARD", "Logged in as " + name);

        JTable table = createTable("Complaint ID", "Student", "Student ID", "Room", "Category",
                "Priority", "Description", "Technician", "Status");
        DefaultTableModel model = (DefaultTableModel) table.getModel();

        JTextField technicianField = new JTextField(15);
        JComboBox<String> statusBox = new JComboBox<>(
                new String[]{"Pending", "Assigned", "In Progress", "Resolved"});
        JComboBox<String> priorityBox = new JComboBox<>(PRIORITIES);

        JButton assignButton = button("ASSIGN TECHNICIAN");
        JButton updateButton = button("UPDATE STATUS");
        JButton refreshButton = button("REFRESH");
        JButton logoutButton = button("LOGOUT");

        Runnable refresh = () -> fill(model, c -> true,
                c -> new Object[]{c.id, c.studentName, c.studentID, c.room, c.category,
                        c.priority, c.description, displayTechnician(c.technician), c.status});

        assignButton.addActionListener(e -> {
            Complaint c = selectedComplaint(table, model);
            if (c == null) return;

            String technician = technicianField.getText().trim();
            if (technician.isEmpty()) {
                showMessage("Enter the technician's name.");
                return;
            }

            c.technician = technician;
            c.status = "Assigned";
            saveComplaints();
            refresh.run();
            showMessage("Complaint assigned to " + technician);
        });

        updateButton.addActionListener(e -> {
            Complaint c = selectedComplaint(table, model);
            if (c == null) return;

            c.status = statusBox.getSelectedItem().toString();
            c.priority = priorityBox.getSelectedItem().toString();
            saveComplaints();
            refresh.run();
            showMessage("Complaint updated successfully!");
        });

        refreshButton.addActionListener(e -> refresh.run());
        logoutButton.addActionListener(e -> showLoginScreen());

        panel.add(buttonRow(whiteLabel("Technician Name:"), technicianField, assignButton,
                whiteLabel("Status:"), statusBox, updateButton,
                whiteLabel("Priority:"), priorityBox));
        panel.add(sectionLabel("ALL COMPLAINTS"));
        panel.add(new JScrollPane(table));
        panel.add(buttonRow(refreshButton, logoutButton));

        refresh.run();
        setDashboard(panel);
    }

    // ================= TECHNICIAN DASHBOARD =================

    static void showTechnicianDashboard(String name) {
        JPanel panel = createDashboardPanel("TECHNICIAN DASHBOARD", "Welcome, " + name);

        JTable table = createTable("Complaint ID", "Student", "Room", "Category",
                "Priority", "Description", "Status");
        DefaultTableModel model = (DefaultTableModel) table.getModel();

        JComboBox<String> statusBox = new JComboBox<>(
                new String[]{"Assigned", "In Progress", "Resolved"});
        JButton updateButton = button("UPDATE STATUS");
        JButton refreshButton = button("REFRESH");
        JButton logoutButton = button("LOGOUT");

        Runnable refresh = () -> fill(model, c -> c.technician.equalsIgnoreCase(name),
                c -> new Object[]{c.id, c.studentName, c.room, c.category,
                        c.priority, c.description, c.status});

        updateButton.addActionListener(e -> {
            Complaint c = selectedComplaint(table, model);

            if (c != null && c.technician.equalsIgnoreCase(name)) {
                c.status = statusBox.getSelectedItem().toString();
                saveComplaints();
                refresh.run();
                showMessage("Complaint status updated successfully!");
            }
        });
        refreshButton.addActionListener(e -> refresh.run());
        logoutButton.addActionListener(e -> showLoginScreen());

        panel.add(buttonRow(whiteLabel("New Status:"), statusBox, updateButton,
                refreshButton, logoutButton));
        panel.add(sectionLabel("ASSIGNED COMPLAINTS"));
        panel.add(new JScrollPane(table));

        refresh.run();
        setDashboard(panel);
    }

    // ================= UI HELPERS =================

    static JPanel createDashboardPanel(String title, String subtitle) {
        JPanel panel = new JPanel();
        panel.setLayout(new BoxLayout(panel, BoxLayout.Y_AXIS));
        panel.setBackground(DARK_BLUE);
        panel.setBorder(BorderFactory.createEmptyBorder(20, 25, 20, 25));

        JLabel heading = label(title, CYAN, 28, true);
        JLabel welcome = label(subtitle, Color.WHITE, 15, false);
        heading.setAlignmentX(Component.CENTER_ALIGNMENT);
        welcome.setAlignmentX(Component.CENTER_ALIGNMENT);

        panel.add(heading);
        panel.add(Box.createVerticalStrut(5));
        panel.add(welcome);
        panel.add(Box.createVerticalStrut(20));
        return panel;
    }

    static JLabel label(String text, Color color, int size, boolean bold) {
        JLabel label = new JLabel(text);
        label.setForeground(color);
        label.setFont(new Font("Arial", bold ? Font.BOLD : Font.PLAIN, size));
        return label;
    }

    static JLabel whiteLabel(String text) {
        return label(text, Color.WHITE, 12, true);
    }

    static JLabel sectionLabel(String text) {
        JLabel label = label(text, CYAN, 17, true);
        label.setBorder(BorderFactory.createEmptyBorder(12, 0, 12, 0));
        return label;
    }

    static JButton button(String text) {
        JButton button = new JButton(text);
        button.setBackground(BRIGHT_BLUE);
        button.setForeground(Color.WHITE);
        button.setFont(new Font("Arial", Font.BOLD, 13));
        button.setFocusPainted(false);
        button.setBorder(BorderFactory.createEmptyBorder(10, 18, 10, 18));
        button.setCursor(new Cursor(Cursor.HAND_CURSOR));
        return button;
    }

    static JPanel buttonRow(Component... items) {
        JPanel row = new JPanel(new FlowLayout());
        row.setBackground(NAVY);
        for (Component c : items) row.add(c);
        return row;
    }

    static JTable createTable(String... columns) {
        JTable table = new JTable(new DefaultTableModel(columns, 0) {
            @Override
            public boolean isCellEditable(int row, int column) {
                return false;
            }
        });
        table.setRowHeight(28);
        table.setFont(new Font("Arial", Font.PLAIN, 12));
        table.setForeground(TEXT);
        table.setBackground(Color.WHITE);
        table.setSelectionBackground(new Color(150, 205, 255));
        table.setSelectionForeground(TEXT);
        table.setAutoResizeMode(JTable.AUTO_RESIZE_OFF);
        table.getTableHeader().setBackground(BLUE);
        table.getTableHeader().setForeground(Color.WHITE);
        table.getTableHeader().setFont(new Font("Arial", Font.BOLD, 12));
        return table;
    }

    /** Clears the table and refills it with the complaints that pass the filter. */
    static void fill(DefaultTableModel model, Predicate<Complaint> filter,
                     Function<Complaint, Object[]> toRow) {
        model.setRowCount(0);
        for (Complaint c : complaints) {
            if (filter.test(c)) model.addRow(toRow.apply(c));
        }
    }

    /** Returns the complaint selected in the table, or null (after warning the user). */
    static Complaint selectedComplaint(JTable table, DefaultTableModel model) {
        int row = table.getSelectedRow();
        if (row == -1) {
            showMessage("Please select a complaint first.");
            return null;
        }
        String id = model.getValueAt(row, 0).toString();
        return complaints.stream().filter(c -> c.id.equals(id)).findFirst().orElse(null);
    }

    static void setDashboard(JPanel panel) {
        frame.setContentPane(panel);
        frame.revalidate();
        frame.repaint();
    }

    static void showMessage(String message) {
        JOptionPane.showMessageDialog(frame, message, "DormDesk", JOptionPane.INFORMATION_MESSAGE);
    }

    static String displayTechnician(String technician) {
        return (technician == null || technician.isEmpty()) ? "Not Assigned" : technician;
    }

    // ================= FILE STORAGE =================

    static String encode(String value) {
        return Base64.getEncoder().encodeToString(value.getBytes(StandardCharsets.UTF_8));
    }

    static String decode(String value) {
        return new String(Base64.getDecoder().decode(value), StandardCharsets.UTF_8);
    }

    static void saveComplaints() {
        save(COMPLAINT_FILE, complaints.stream().map(Complaint::toArray).collect(Collectors.toList()));
    }

    /** Writes each row as Base64-encoded fields separated by '|'. */
    static void save(String file, List<String[]> rows) {
        try (BufferedWriter writer = new BufferedWriter(new FileWriter(file))) {
            for (String[] row : rows) {
                writer.write(Arrays.stream(row).map(DormDesk::encode).collect(Collectors.joining("|")));
                writer.newLine();
            }
        } catch (IOException e) {
            showMessage("Error saving " + file + ": " + e.getMessage());
        }
    }

    /** Reads rows with exactly 'columns' fields; damaged lines are skipped. */
    static List<String[]> load(String file, int columns) {
        List<String[]> rows = new ArrayList<>();
        File f = new File(file);
        if (!f.exists()) return rows;

        try (BufferedReader reader = new BufferedReader(new FileReader(f))) {
            String line;
            while ((line = reader.readLine()) != null) {
                try {
                    String[] data = line.split("\\|", -1);
                    if (data.length == columns) {
                        rows.add(Arrays.stream(data).map(DormDesk::decode).toArray(String[]::new));
                    }
                } catch (Exception ignored) {
                    // Skip damaged record
                }
            }
        } catch (IOException e) {
            System.out.println("Error loading " + file + ": " + e.getMessage());
        }
        return rows;
    }
}

// ================= COMPLAINT CLASS =================

class Complaint {

    String id, studentName, studentID, room, category, priority, description, technician, status;

    /** Order: id, studentName, studentID, room, category, priority, description, technician, status */
    Complaint(String[] f) {
        id = f[0];
        studentName = f[1];
        studentID = f[2];
        room = f[3];
        category = f[4];
        priority = f[5];
        description = f[6];
        technician = f[7];
        status = f[8];
    }

    String[] toArray() {
        return new String[]{id, studentName, studentID, room, category,
                priority, description, technician, status};
    }
}
