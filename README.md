# trabalho1BimPOO_AnnaFlAVIA
#  SkyBlue Connect - Aplicativo com Interface Gráfica


O **SkyBlue Connect** é um sistema de mensagens com interface gráfica desenvolvido em Java utilizando a biblioteca Swing. O objetivo é proporcionar uma experiência mais visual e interativa para o usuário.

---


* Cadastro simples de usuário
* Envio de mensagens
* Exibição das mensagens na tela
* Interface amigável

---

##  Conceitos de POO aplicados

* Encapsulamento
* Abstração
* Organização em classes
* Reutilização de código

---

##  Código com Interface Gráfica (Swing)

### Classe Principal com Tela


package bimPOO;

import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class trabalho1BimPOO extends JFrame {

    private JTextField campoMensagem;
    private JTextArea areaChat;
    private JButton botaoEnviar;

    public trabalho1BimPOO() {

        setTitle("SkyBlue Connect");
        setSize(400, 400);
        setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        setLocationRelativeTo(null); // centraliza a tela
        setLayout(new BorderLayout());

        // Área do chat
        areaChat = new JTextArea();
        areaChat.setEditable(false);
        areaChat.setFont(new Font("Arial", Font.PLAIN, 14));

        JScrollPane scroll = new JScrollPane(areaChat);

        // Campo de mensagem
        campoMensagem = new JTextField();

        // Botão
        botaoEnviar = new JButton("Enviar");

        // Ação do botão
        botaoEnviar.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                enviarMensagem();
            }
        });

        // Permitir enviar com ENTER
        campoMensagem.addActionListener(new ActionListener() {
            public void actionPerformed(ActionEvent e) {
                enviarMensagem();
            }
        });

        // Painel inferior (campo + botão lado a lado)
        JPanel painelInferior = new JPanel(new BorderLayout());
        painelInferior.add(campoMensagem, BorderLayout.CENTER);
        painelInferior.add(botaoEnviar, BorderLayout.EAST);

        // Adicionando na tela
        add(scroll, BorderLayout.CENTER);
        add(painelInferior, BorderLayout.SOUTH);
    }

    private void enviarMensagem() {
        String msg = campoMensagem.getText().trim();

        if (!msg.isEmpty()) {
            areaChat.append("Você: " + msg + "\n");
            campoMensagem.setText("");
        }
    }

    public static void main(String[] args) {
        new trabalho1BimPOO().setVisible(true);
    }
}

---

 **_Como funciona_**

* Uma janela será aberta
* O usuário digita a mensagem
* Clica em "Enviar"
* A mensagem aparece na tela

---

---


