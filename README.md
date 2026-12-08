
import tkinter as tk
from tkinter import messagebox
import random

root = tk.Tk()
root.title("Acelitas1")
root.geometry("600x600")
root.configure(background="#ffc8dd")

def move_button_1(event):
    x = random.randint(50, 500)
    y = random.randint(150, 500)
    button_1.place(x=x, y=y)

def accepted():
    messagebox.showinfo(
        "Meu amor",
        "Eu te amo, meu amor! Lanchinho mais tarde? ❤️"
    )

def denied():
    button_1.destroy()
    messagebox.showinfo(
        "Ops!",
        "Não vale fugir da pergunta! ❤️"
    )

# Título
text_id = tk.Label(
    root,
    bg="#ffc8dd",
    text="Quer namorar comigo?",
    fg="#590d22",
    font=("Montserrat", 24, "bold")
)
text_id.pack(pady=80)

# Botão SIM
button_2 = tk.Button(
    root,
    text="Sim ❤️",
    bg="#ff4d6d",
    fg="white",
    command=accepted,
    relief=tk.RIDGE,
    bd=3,
    font=("Montserrat", 14, "bold")
)
button_2.pack(pady=20)

# Botão NÃO
button_1 = tk.Button(
    root,
    text="Não",
    bg="#ffb3c1",
    command=denied,
    relief=tk.RIDGE,
    bd=3,
    font=("Montserrat", 12, "bold")
)
button_1.place(x=260, y=350)

# Faz o botão NÃO fugir do mouse
button_1.bind("<Enter>", move_button_1)

root.mainloop()
