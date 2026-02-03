import tkinter as tk

root = tk.Tk()
root.title("Залишок грошей")
root.geometry("400x350")

tk.Label(root, text="Сума грошей (грн):").pack()
entry_s = tk.Entry(root)
entry_s.pack()

tk.Label(root, text="Ціна печива за 1 кг (грн):").pack()
entry_c = tk.Entry(root)
entry_c.pack()

tk.Label(root, text="Ціна молока (грн за пакет):").pack()
entry_m = tk.Entry(root)
entry_m.pack()

tk.Label(root, text="Ціна хліба (грн):").pack()
entry_h = tk.Entry(root)
entry_h.pack()

tk.Label(root, text="Залишок грошей (грн):").pack()
entry_result = tk.Entry(root)
entry_result.pack()

def calculate():
    S = float(entry_s.get())
    C = float(entry_c.get())
    M = float(entry_m.get())
    H = float(entry_h.get())

    result = S - (0.4 * C + 2 * M + H)

    entry_result.delete(0, tk.END)
    entry_result.insert(0, str(result))

tk.Button(root, text="Обчислити", command=calculate).pack(pady=10)

root.mainloop()
