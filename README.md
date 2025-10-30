# Buscaminas-2.0

import tkinter as tk
import random
from tkinter import messagebox

class Buscaminas:
    def __init__(self, master, tam=8, minas=10):
        self.master = master
        self.tam = tam
        self.minas_total = minas

        self.master.title("Buscaminas 🧨")
        self.master.config(bg="#2e2e2e")  # fondo gris oscuro
        self.master.bind("<r>", self.reiniciar)
        self.master.bind("<R>", self.reiniciar)

        # Marcos
        self.frame_superior = tk.Frame(self.master, bg="#2e2e2e")
        self.frame_superior.pack(pady=5)
        self.frame_tablero = tk.Frame(self.master, bg="#2e2e2e")
        self.frame_tablero.pack()

        # Contador de minas
        self.contador_label = tk.Label(
            self.frame_superior,
            text=f"🚩 Minas restantes: {self.minas_total}",
            font=("Arial", 12, "bold"),
            fg="white",
            bg="#2e2e2e"
        )
        self.contador_label.pack()

        # Botón de reinicio
        self.boton_reiniciar = tk.Button(
            self.frame_superior,
            text="🔁 Reiniciar (R)",
            command=self.reiniciar,
            bg="#4a4a4a",
            fg="white",
            activebackground="#5a5a5a",
            relief=tk.RAISED
        )
        self.boton_reiniciar.pack(pady=3)

        self.crear_tablero()

    def crear_tablero(self):
        for widget in self.frame_tablero.winfo_children():
            widget.destroy()

        self.botones = []
        self.minas = set()
        self.descubiertos = set()
        self.banderas = set()
        self.juego_terminado = False

        for i in range(self.tam):
            fila = []
            for j in range(self.tam):
                b = tk.Button(
                    self.frame_tablero,
                    text="",
                    width=3,
                    height=1,
                    font=("Arial", 10, "bold"),
                    bg="#5a5a5a",  # gris medio
                    fg="white",
                    relief=tk.RAISED,
                    activebackground="#6a6a6a"
                )
                b.grid(row=i, column=j, padx=1, pady=1)
                b.bind("<Button-1>", lambda e, x=i, y=j: self.click_izquierdo(x, y))
                b.bind("<Button-3>", lambda e, x=i, y=j: self.click_derecho(x, y))
                fila.append(b)
            self.botones.append(fila)

        # Colocar minas aleatorias
        while len(self.minas) < self.minas_total:
            x, y = random.randint(0, self.tam - 1), random.randint(0, self.tam - 1)
            self.minas.add((x, y))

        self.actualizar_contador()

    def actualizar_contador(self):
        minas_restantes = self.minas_total - len(self.banderas)
        self.contador_label.config(text=f"🚩 Minas restantes: {minas_restantes}")

    def contar_minas(self, x, y):
        count = 0
        for i in range(x - 1, x + 2):
            for j in range(y - 1, y + 2):
                if (i, j) in self.minas and 0 <= i < self.tam and 0 <= j < self.tam:
                    count += 1
        return count

    def click_izquierdo(self, x, y):
        if self.juego_terminado or (x, y) in self.descubiertos or (x, y) in self.banderas:
            return

        boton = self.botones[x][y]
        if (x, y) in self.minas:
            boton.config(text="💣", bg="#c0392b")
            self.mostrar_minas()
            messagebox.showinfo("Fin del juego", "💥 ¡Has perdido!")
            self.juego_terminado = True
            return

        minas_alrededor = self.contar_minas(x, y)
        colores = ["#b0b0b0", "#5dade2", "#58d68d", "#f4d03f", "#e67e22", "#e74c3c"]
        color_texto = colores[min(minas_alrededor, len(colores)-1)] if minas_alrededor > 0 else "white"

        boton.config(
            text=str(minas_alrededor) if minas_alrededor > 0 else "",
            bg="#7b7b7b",
            fg=color_texto,
            relief=tk.SUNKEN
        )
        self.descubiertos.add((x, y))

        if minas_alrededor == 0:
            for i in range(x - 1, x + 2):
                for j in range(y - 1, y + 2):
                    if 0 <= i < self.tam and 0 <= j < self.tam:
                        self.click_izquierdo(i, j)

        if self.verificar_ganador():
            messagebox.showinfo("¡Ganaste!", "🎉 ¡Has encontrado todas las minas!")
            self.juego_terminado = True

    def click_derecho(self, x, y):
        if self.juego_terminado or (x, y) in self.descubiertos:
            return
        boton = self.botones[x][y]
        if (x, y) in self.banderas:
            self.banderas.remove((x, y))
            boton.config(text="", bg="#5a5a5a")
        else:
            self.banderas.add((x, y))
            boton.config(text="🚩", bg="#888844")
        self.actualizar_contador()

    def mostrar_minas(self):
        for (x, y) in self.minas:
            if (x, y) not in self.descubiertos:
                self.botones[x][y].config(text="💣", bg="#c0392b")

    def verificar_ganador(self):
        total = self.tam * self.tam
        return len(self.descubiertos) == total - self.minas_total

    def reiniciar(self, event=None):
        self.crear_tablero()


# --- MENÚ PERSONALIZABLE ---
class MenuInicio:
    def __init__(self, master):
        self.master = master
        self.master.title("Buscaminas - Configuración personalizada")
        self.master.config(bg="#2e2e2e")

        tk.Label(master, text="💣 Configura tu juego", font=("Arial", 14, "bold"), fg="white", bg="#2e2e2e").pack(pady=10)

        frame1 = tk.Frame(master, bg="#2e2e2e")
        frame1.pack(pady=5)
        tk.Label(frame1, text="Tamaño del tablero (mín 4, máx 32):", bg="#2e2e2e", fg="white").pack(side=tk.LEFT)
        self.entry_tam = tk.Entry(frame1, width=5)
        self.entry_tam.insert(0, "8")
        self.entry_tam.pack(side=tk.LEFT)

        frame2 = tk.Frame(master, bg="#2e2e2e")
        frame2.pack(pady=5)
        tk.Label(frame2, text="Cantidad de minas:", bg="#2e2e2e", fg="white").pack(side=tk.LEFT)
        self.entry_minas = tk.Entry(frame2, width=5)
        self.entry_minas.insert(0, "10")
        self.entry_minas.pack(side=tk.LEFT)

        tk.Button(
            master, text="🎮 Iniciar juego", font=("Arial", 12, "bold"),
            bg="#4a4a4a", fg="white", activebackground="#5a5a5a",
            command=self.iniciar_juego
        ).pack(pady=10)

        tk.Label(
            master,
            text="🖱️ Izquierdo: descubrir | 🚩 Derecho: bandera | 🔁 R: reiniciar",
            font=("Arial", 9),
            bg="#2e2e2e",
            fg="#cccccc"
        ).pack(pady=10)

    def iniciar_juego(self):
        try:
            tam = int(self.entry_tam.get())
            minas = int(self.entry_minas.get())
        except ValueError:
            messagebox.showerror("Error", "Por favor, ingresa números válidos.")
            return

        if tam < 4 or tam > 32:
            messagebox.showerror("Error", "El tamaño debe estar entre 4 y 32.")
            return

        max_minas = tam * tam - 1
        if minas < 1 or minas > max_minas:
            messagebox.showerror("Error", f"El número de minas debe estar entre 1 y {max_minas}.")
            return

        if minas > (tam * tam) * 0.6:
            messagebox.showwarning("Demasiadas minas", "⚠️ Has elegido muchas minas, puede ser muy difícil.")
        
        self.master.destroy()
        root = tk.Tk()
        Buscaminas(root, tam, minas)
        root.mainloop()


# --- EJECUCIÓN PRINCIPAL ---
if __name__ == "__main__":
    root = tk.Tk()
    MenuInicio(root)
    root.mainloop()

