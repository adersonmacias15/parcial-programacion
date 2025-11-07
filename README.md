# parcial-programacion

[MainFrame.java](https://github.com/user-attachments/files/23425854/MainFrame.java)
//Anderson Macias - Nicol Polo - Lina Alvarez
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.List;
import java.util.Optional;
import java.time.temporal.ChronoUnit;
import javax.swing.*;
import java.awt.*;

class Prestamo {
    private Material material;
    private String nombreUsuario;
    private LocalDate fechaPrestamo;
    private LocalDate fechaDevolucion; // null si no se ha devuelto
    private int diasPermitidos;

    public Prestamo(Material material, String nombreUsuario, LocalDate fechaPrestamo, int diasPermitidos) {
        this.material = material;
        this.nombreUsuario = nombreUsuario;
        this.fechaPrestamo = fechaPrestamo;
        this.diasPermitidos = diasPermitidos;
        this.fechaDevolucion = null;
    }

    public Material getMaterial() { return material; }
    public String getNombreUsuario() { return nombreUsuario; }
    public LocalDate getFechaPrestamo() { return fechaPrestamo; }
    public LocalDate getFechaDevolucion() { return fechaDevolucion; }
    public void setFechaDevolucion(LocalDate fecha) { this.fechaDevolucion = fecha; }

    // Calcula días de retraso
    public long diasRetraso() {
        LocalDate fin = (fechaDevolucion == null ? LocalDate.now() : fechaDevolucion);
        long dias = ChronoUnit.DAYS.between(fechaPrestamo, fin);
        long retraso = dias - diasPermitidos;
        return retraso > 0 ? retraso : 0;
    }

    // Calcula multa
    public double calcularMulta(double tarifaPorDia) {
        return diasRetraso() * tarifaPorDia;
    }

    @Override
    public String toString() {
        return material.getId() + " - " + material.getTitulo() + " | Usuario: " + nombreUsuario +
               " | Prestado: " + fechaPrestamo +
               (fechaDevolucion == null ? " | (No devuelto)" : " | Dev: " + fechaDevolucion);
    }
}

class Material {
    protected String id;         
    protected String titulo;
    protected String tipo;       
    protected boolean prestado;  

    // Constructor
    public Material(String id, String titulo, String tipo) {
        this.id = id;
        this.titulo = titulo;
        this.tipo = tipo;
        this.prestado = false;
    }

    // Getters y setters
    public String getId() { return id; }
    public String getTitulo() { return titulo; }
    public String getTipo() { return tipo; }
    public boolean isPrestado() { return prestado; }

    public void setPrestado(boolean prestado) { this.prestado = prestado; }

    @Override
    public String toString() {
        return id + " - " + titulo + " (" + tipo + ") " + (prestado ? "[Prestado]" : "[Disponible]");
    }
}

class Libro extends Material {
    private String autor;
    private int paginas;

    public Libro(String id, String titulo, String autor, int paginas) {
        super(id, titulo, "Libro");
        this.autor = autor;
        this.paginas = paginas;
    }

    public String getAutor() { return autor; }
    public int getPaginas() { return paginas; }

    @Override
    public String toString() {
        return super.toString() + " - " + autor + " - " + paginas + " pág.";
    }
}

class Biblioteca {
    private List<Material> inventario;
    private List<Prestamo> prestamos;

    public Biblioteca() {
        inventario = new ArrayList<>();
        prestamos = new ArrayList<>();
        cargarEjemplo();
    }

    public void agregarMaterial(Material m) {
        inventario.add(m);
    }

    public List<Material> getInventario() { return inventario; }
    public List<Prestamo> getPrestamos() { return prestamos; }

    public Optional<Material> buscarPorId(String id) {
        return inventario.stream().filter(m -> m.getId().equalsIgnoreCase(id)).findFirst();
    }

    public String prestar(String idMaterial, String nombreUsuario, LocalDate fechaPrestamo, int diasPermitidos) {
        Optional<Material> opt = buscarPorId(idMaterial);
        if (!opt.isPresent()) return "Material no encontrado.";
        Material m = opt.get();
        if (m.isPrestado()) return "El material ya está prestado.";
        m.setPrestado(true);
        Prestamo p = new Prestamo(m, nombreUsuario, fechaPrestamo, diasPermitidos);
        prestamos.add(p);
        return "Préstamo registrado correctamente.";
    }

    public String devolver(String idMaterial, LocalDate fechaDevolucion) {
        Optional<Prestamo> opt = prestamos.stream()
                .filter(p -> p.getMaterial().getId().equalsIgnoreCase(idMaterial) && p.getFechaDevolucion() == null)
                .findFirst();
        if (!opt.isPresent()) return "No existe préstamo activo para ese material.";
        Prestamo p = opt.get();
        p.setFechaDevolucion(fechaDevolucion);
        p.getMaterial().setPrestado(false);
        return "Devolución registrada. Multa: " + p.calcularMulta(2000) + " (COP)";
    }

    public String consultarMulta(String idMaterial, double tarifaPorDia) {
        Optional<Prestamo> opt = prestamos.stream()
                .filter(p -> p.getMaterial().getId().equalsIgnoreCase(idMaterial))
                .reduce((first, second) -> second); 
        if (!opt.isPresent()) return "No hay registro de préstamo para ese material.";
        Prestamo p = opt.get();
        double multa = p.calcularMulta(tarifaPorDia);
        return "Multa actual: " + multa + " (COP). Días de retraso: " + p.diasRetraso();
    }

    // Base de datos 
    private void cargarEjemplo() {
        // Libros sobre programación y tecnología
        agregarMaterial(new Libro("L001", "Programación en Java", "Juan Pérez", 450));
        agregarMaterial(new Libro("L002", "Estructuras de Datos", "Ana Gómez", 380));
        agregarMaterial(new Libro("L003", "Bases de Datos", "Carlos Ruiz", 320));
        agregarMaterial(new Libro("L004", "Desarrollo Web con HTML y CSS", "Laura Rojas", 290));
        agregarMaterial(new Libro("L005", "Inteligencia Artificial Básica", "Miguel Torres", 510));
        agregarMaterial(new Libro("L006", "Redes de Computadores", "Paula Martínez", 410));
        agregarMaterial(new Libro("L007", "Python para Principiantes", "Andrés Díaz", 350));
        agregarMaterial(new Libro("L008", "Sistemas Operativos", "Fernando Gutiérrez", 400));
        agregarMaterial(new Libro("L009", "Ciberseguridad para Todos", "Juliana Herrera", 420));
        agregarMaterial(new Libro("L010", "Desarrollo de Apps Móviles", "Camilo García", 360));

        // Revistas tecnológicas
        agregarMaterial(new Material("R001", "Revista Tecnología Hoy", "Revista"));
        agregarMaterial(new Material("R002", "Innovación Digital", "Revista"));
        agregarMaterial(new Material("R003", "Computación y Futuro", "Revista"));
        agregarMaterial(new Material("R004", "Revista Ciencia y Software", "Revista"));
        agregarMaterial(new Material("R005", "Tendencias en IA", "Revista"));

        // Tesis académicas
        agregarMaterial(new Material("T001", "Tesis: Machine Learning en Agricultura", "Tesis"));
        agregarMaterial(new Material("T002", "Tesis: Seguridad Informática en Redes", "Tesis"));
        agregarMaterial(new Material("T003", "Tesis: Big Data para Salud Pública", "Tesis"));
        agregarMaterial(new Material("T004", "Tesis: Blockchain en Finanzas", "Tesis"));
        agregarMaterial(new Material("T005", "Tesis: Realidad Virtual Educativa", "Tesis"));
    }
}

public class MainFrame extends JFrame {
    private Biblioteca biblioteca;
    private JTextArea salidaArea;

    public MainFrame() {
        biblioteca = new Biblioteca();
        initUI();
    }

    private void initUI() {
        setTitle("Menú Biblioteca - ETITC");
        setSize(700, 450);
        setLocationRelativeTo(null);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);

        JPanel panel = new JPanel(new BorderLayout(10,10));
        getContentPane().add(panel);

        JLabel titulo = new JLabel("Menú Biblioteca", SwingConstants.CENTER);
        titulo.setFont(new Font("SansSerif", Font.BOLD, 20));
        panel.add(titulo, BorderLayout.NORTH);

        salidaArea = new JTextArea();
        salidaArea.setEditable(false);
        JScrollPane scroll = new JScrollPane(salidaArea);
        panel.add(scroll, BorderLayout.CENTER);

        JPanel botones = new JPanel(new GridLayout(1,5,5,5));
        JButton btnInventario = new JButton("1 - Inventario");
        JButton btnPrestamo = new JButton("2 - Préstamo");
        JButton btnDevolucion = new JButton("3 - Devolución");
        JButton btnMultas = new JButton("4 - Multas");
        JButton btnSalir = new JButton("5 - Salir");

        botones.add(btnInventario);
        botones.add(btnPrestamo);
        botones.add(btnDevolucion);
        botones.add(btnMultas);
        botones.add(btnSalir);
        panel.add(botones, BorderLayout.SOUTH);

        btnInventario.addActionListener(e -> mostrarInventario());
        btnPrestamo.addActionListener(e -> accionPrestamo());
        btnDevolucion.addActionListener(e -> accionDevolucion());
        btnMultas.addActionListener(e -> accionMultas());
        btnSalir.addActionListener(e -> System.exit(0));

        mostrarInventario();
    }

    // Mostrar inventario
    private void mostrarInventario() {
        StringBuilder sb = new StringBuilder("=== Inventario ===\n");
        for (Material m : biblioteca.getInventario()) {
            sb.append(m.toString()).append("\n");
        }
        salidaArea.setText(sb.toString());
    }

    // préstamo
    private void accionPrestamo() {
        String id = JOptionPane.showInputDialog(this, "Ingrese ID del material a prestar (ej: L001):");
        if (id == null || id.trim().isEmpty()) return;

        String usuario = JOptionPane.showInputDialog(this, "Nombre del usuario:");
        if (usuario == null || usuario.trim().isEmpty()) return;

        JOptionPane.showMessageDialog(this, "Ahora ingrese la fecha del préstamo (día, mes, año)");
        String diaStr = JOptionPane.showInputDialog(this, "Día (ej: 1):");
        String mesStr = JOptionPane.showInputDialog(this, "Mes (ej: 10):");
        String anioStr = JOptionPane.showInputDialog(this, "Año (ej: 2025):");

        int dia = 1, mes = 1, anio = 2025;
        try {
            dia = Integer.parseInt(diaStr);
            mes = Integer.parseInt(mesStr);
            anio = Integer.parseInt(anioStr);
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Error en la fecha. Se usará la fecha actual.");
            LocalDate hoy = LocalDate.now();
            dia = hoy.getDayOfMonth();
            mes = hoy.getMonthValue();
            anio = hoy.getYear();
        }

        LocalDate fechaPrestamo = LocalDate.of(anio, mes, dia);

        String diasStr = JOptionPane.showInputDialog(this, "Días permitidos (ej: 7):");
        int dias = 7;
        try { dias = Integer.parseInt(diasStr); } catch (Exception ex) { dias = 7; }

        String msg = biblioteca.prestar(id.trim(), usuario.trim(), fechaPrestamo, dias);
        JOptionPane.showMessageDialog(this, msg);
        mostrarInventario();
    }

    // Devolución 
    private void accionDevolucion() {
        String id = JOptionPane.showInputDialog(this, "Ingrese ID del material a devolver (ej: L001):");
        if (id == null || id.trim().isEmpty()) return;

        JOptionPane.showMessageDialog(this, "Ahora ingrese la fecha de devolución (día, mes, año)");
        String diaStr = JOptionPane.showInputDialog(this, "Día (ej: 1):");
        String mesStr = JOptionPane.showInputDialog(this, "Mes (ej: 10):");
        String anioStr = JOptionPane.showInputDialog(this, "Año (ej: 2025):");

        int dia = 1, mes = 1, anio = 2025;
        try {
            dia = Integer.parseInt(diaStr);
            mes = Integer.parseInt(mesStr);
            anio = Integer.parseInt(anioStr);
        } catch (Exception e) {
            JOptionPane.showMessageDialog(this, "Error en la fecha. Se usará la fecha actual.");
            LocalDate hoy = LocalDate.now();
            dia = hoy.getDayOfMonth();
            mes = hoy.getMonthValue();
            anio = hoy.getYear();
        }

        LocalDate fechaDevolucion = LocalDate.of(anio, mes, dia);

        String respuesta = biblioteca.devolver(id.trim(), fechaDevolucion);
        JOptionPane.showMessageDialog(this, respuesta);
        mostrarInventario();
    }

    // Consultar multas 
    private void accionMultas() {
        String id = JOptionPane.showInputDialog(this, "Ingrese ID del material para consultar multa (ej: L001):");
        if (id == null || id.trim().isEmpty()) return;
        String res = biblioteca.consultarMulta(id.trim(), 2000);
        JOptionPane.showMessageDialog(this, res);
    }

    // Método main 
    public static void main(String[] args) {
        SwingUtilities.invokeLater(() -> {
            MainFrame mf = new MainFrame();
            mf.setVisible(true);
        });
    }
}
