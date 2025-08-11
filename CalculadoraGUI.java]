package Exercicios;

import java.awt.EventQueue;
import javax.swing.JFrame;
import javax.swing.JLabel;
import javax.swing.JOptionPane;
import javax.swing.JTextField;
import javax.swing.JButton;
import java.awt.event.ActionListener;
import java.awt.event.ActionEvent;
import java.awt.Color;

public class Exe3 {

    private JFrame frmCalculadora;
    private JTextField txt1;
    private JTextField txt2;
    private JTextField txtTotal;

    public static void main(String[] args) {
        EventQueue.invokeLater(new Runnable() {
            public void run() {
                try {
                    Exe3 window = new Exe3();
                    window.frmCalculadora.setVisible(true);
                } catch (Exception e) {
                    e.printStackTrace();
                }
            }
        });
    }
    public Exe3() {
        initialize();
    }

    private void initialize() {
        frmCalculadora = new JFrame();
        frmCalculadora.setTitle("Calculadora");
        frmCalculadora.getContentPane().setBackground(new Color(59, 59, 59));
        frmCalculadora.setBounds(100, 100, 450, 300);
        frmCalculadora.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frmCalculadora.getContentPane().setLayout(null);
        
        JLabel lblN1 = new JLabel("Número 1: ");
        lblN1.setForeground(new Color(255, 255, 255));
        lblN1.setBounds(59, 63, 71, 14);
        frmCalculadora.getContentPane().add(lblN1);
        
        JLabel lblN2 = new JLabel("Número 2:");
        lblN2.setForeground(new Color(255, 255, 255));
        lblN2.setBounds(59, 104, 71, 14);
        frmCalculadora.getContentPane().add(lblN2);
        
        txt1 = new JTextField();
        txt1.setForeground(new Color(255, 255, 255));
        txt1.setBackground(new Color(41, 41, 41));
        txt1.setBounds(120, 60, 86, 20);
        frmCalculadora.getContentPane().add(txt1);
        txt1.setColumns(10);
        
        txt2 = new JTextField();
        txt2.setBackground(new Color(41, 41, 41));
        txt2.setForeground(new Color(255, 255, 255));
        txt2.setColumns(10);
        txt2.setBounds(120, 101, 86, 20);
        frmCalculadora.getContentPane().add(txt2);
        
        JButton btnSoma = new JButton("SOMA");
        btnSoma.setForeground(new Color(255, 255, 255));
        btnSoma.setBackground(new Color(255, 128, 0));
        btnSoma.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                double num1, num2, resultado;
                num1 = Double.parseDouble(txt1.getText().trim());
                num2 = Double.parseDouble(txt2.getText().trim());
                resultado = num1 + num2;
                txtTotal.setText(String.format("%.2f", resultado));
            }
        });
        btnSoma.setBounds(284, 27, 111, 20);
        frmCalculadora.getContentPane().add(btnSoma);
        
        JButton btnSubtracao = new JButton("SUBTRAI");
        btnSubtracao.setBackground(new Color(255, 128, 0));
        btnSubtracao.setForeground(new Color(255, 255, 255));
        btnSubtracao.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                double num1, num2, resultado;
                num1 = Double.parseDouble(txt1.getText().trim());
                num2 = Double.parseDouble(txt2.getText().trim());
                resultado = num1 - num2;
                txtTotal.setText(String.format("%.2f", resultado));
            }
        });
        btnSubtracao.setBounds(284, 61, 111, 18);
        frmCalculadora.getContentPane().add(btnSubtracao);
        
        JButton btnMultiplica = new JButton("MULTIPLICA");
        btnMultiplica.setForeground(new Color(255, 255, 255));
        btnMultiplica.setBackground(new Color(255, 128, 0));
        btnMultiplica.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                double num1, num2, resultado;
                num1 = Double.parseDouble(txt1.getText().trim());
                num2 = Double.parseDouble(txt2.getText().trim());
                resultado = num1 * num2;
                txtTotal.setText(String.format("%.2f", resultado));
            }
        });
        btnMultiplica.setBounds(284, 90, 111, 20);
        frmCalculadora.getContentPane().add(btnMultiplica);
        
        JButton btnDivide = new JButton("DIVIDE");
        btnDivide.setBackground(new Color(255, 128, 0));
        btnDivide.setForeground(new Color(255, 255, 255));
        btnDivide.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                double num1, num2, resultado;
                num1 = Double.parseDouble(txt1.getText().trim());
                num2 = Double.parseDouble(txt2.getText().trim());
                if (num2 != 0) {
                    resultado = num1 / num2;
                    txtTotal.setText(String.format("%.2f", resultado));
                } else {
                    JOptionPane.showMessageDialog(null, "Não é possível dividir por zero!", "Erro", JOptionPane.ERROR_MESSAGE);
                }
            }
        });
        btnDivide.setBounds(284, 123, 111, 20);
        frmCalculadora.getContentPane().add(btnDivide);
        
        JButton btnSair = new JButton("Sair");
        btnSair.setBackground(new Color(185, 0, 0));
        btnSair.setForeground(new Color(255, 255, 255));
        btnSair.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                frmCalculadora.dispose(); // Fecha apenas a janela
            }
        });
        btnSair.setBounds(284, 221, 111, 29);
        frmCalculadora.getContentPane().add(btnSair);
        
        JButton btnLimpa = new JButton("LIMPA");
        btnLimpa.setForeground(new Color(255, 255, 255));
        btnLimpa.setBackground(new Color(255, 128, 0));
        btnLimpa.addActionListener(new ActionListener() {
        	public void actionPerformed(ActionEvent e) {
                txt1.setText(""); 
                txt2.setText(""); 
                txtTotal.setText(""); 

        	}
        });
        btnLimpa.setBounds(284, 190, 111, 20);
        frmCalculadora.getContentPane().add(btnLimpa);
        
        JLabel lblResultado = new JLabel("Resultado:");
        lblResultado.setForeground(new Color(255, 255, 255));
        lblResultado.setBounds(59, 166, 71, 14);
        frmCalculadora.getContentPane().add(lblResultado);
        
        txtTotal = new JTextField();
        txtTotal.setForeground(new Color(255, 255, 255));
        txtTotal.setBackground(new Color(41, 41, 41));
        txtTotal.setColumns(10);
        txtTotal.setBounds(95, 191, 111, 20);
        frmCalculadora.getContentPane().add(txtTotal);
    }
}
