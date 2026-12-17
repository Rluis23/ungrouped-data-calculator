[Ungrouped_Data_median_Quartile_Decile_Percentile.py](https://github.com/user-attachments/files/36512669/Ungrouped_Data_median_Quartile_Decile_Percentile.py)# ungrouped-data-calculator
python code calculator for getting the median, quartile, decile, percentile

[Uploading Ungro'''
Ungrouped Data Calculator
Calculates Median, Quartiles, Deciles, and Percentiles with GUI

Members:
- ICARO, Ralph Joaquin M.
- Seguin, Ram Luis L.
'''
import tkinter as tk
from tkinter import messagebox

# Function to convert input into a list of numbers
# Accepts: 1 2 3 4 5 or 1,2,3,4,5 or 1, 2, 3,4
def get_numbers():
    raw = entry_numbers.get("1.0", tk.END)  # get all text from Text widget
    try:
        numbers = [float(x) for x in raw.replace(",", " ").split() if x.strip() != ""]
        if len(numbers) == 0:
            raise ValueError
        numbers.sort()
        return numbers
    except:
        messagebox.showerror("Error", "Please enter valid numbers separated by commas or spaces.")
        return None



# Percentile interpolation function 
def get_percentile(numbers, p):
    n = len(numbers)
    r = (p / 100) * (n + 1)
    if r <= 1:
        return numbers[0]
    elif r >= n:
        return numbers[-1]
    else:
        f = int(r - 1)
        c = r - 1 - f
        return numbers[f] + c * (numbers[f + 1] - numbers[f])

# Function to round based on selected decimal places
def format_value(value):
    dp = decimal_places.get()
    return f"{value:.{dp}f}"

# Calculation functions
def calc_median():
    numbers = get_numbers()
    if numbers is None: return
    n = len(numbers)
    median = numbers[n // 2] if n % 2 == 1 else (numbers[n//2 - 1] + numbers[n//2]) / 2
    messagebox.showinfo("Median", f"Sorted Numbers: {numbers}\nMedian = {format_value(median)}")

def calc_quartile():
    numbers = get_numbers()
    if numbers is None: return
    choice = entry_quartile.get().strip()
    if choice not in ["1", "2", "3"]:
        messagebox.showerror("Invalid", "Enter Q1, Q2, or Q3 (1, 2, or 3).")
        return
    p = 25 * int(choice)
    q_value = get_percentile(numbers, p)
    messagebox.showinfo("Quartile", f"Sorted Numbers: {numbers}\nQ{choice} = {format_value(q_value)}")

def calc_decile():
    numbers = get_numbers()
    if numbers is None: return
    choice = entry_decile.get().strip()
    if not choice.isdigit() or not (1 <= int(choice) <= 9):
        messagebox.showerror("Invalid", "Enter decile from 1 to 9.")
        return
    p = 10 * int(choice)
    d_value = get_percentile(numbers, p)
    messagebox.showinfo("Decile", f"Sorted Numbers: {numbers}\nD{choice} = {format_value(d_value)}")

def calc_percentile():
    numbers = get_numbers()
    if numbers is None: return
    choice = entry_percentile.get().strip()
    if not choice.isdigit() or not (1 <= int(choice) <= 99):
        messagebox.showerror("Invalid", "Enter percentile from 1 to 99.")
        return
    p = int(choice)
    p_value = get_percentile(numbers, p)
    messagebox.showinfo("Percentile", f"Sorted Numbers: {numbers}\n{choice}th Percentile = {format_value(p_value)}")

# ----------------------------------------
# Clear all input fields
# ----------------------------------------
def clear_all():
    entry_numbers.delete("1.0", tk.END)
    entry_quartile.delete(0, tk.END)
    entry_decile.delete(0, tk.END)
    entry_percentile.delete(0, tk.END)




# GUI Layout
window = tk.Tk()
window.title("Ungrouped Data Calculator")
window.geometry("800x680")
window.configure(bg="#f0f8ff")  # Light blue background wag na baguhin please T_T

# Title
tk.Label(window, text="Ungrouped Data Calculator", font=("Arial", 16, "bold"), bg="#f0f8ff").pack(pady=10)

# ---------------- Input Frame ----------------
input_frame = tk.Frame(window, bg="#f0f8ff")
input_frame.pack(pady=5, padx=10, fill="x")

tk.Label(input_frame, text="Enter numbers (comma or space separated):", font=("Arial", 11), bg="#f0f8ff").pack(anchor="w")

# Mag Text widget nalang para sa multi-line input
text_frame = tk.Frame(input_frame)
text_frame.pack(fill="x", pady=5)

entry_numbers = tk.Text(text_frame, height=4, wrap="none", font=("Arial", 11))
entry_numbers.pack(side="left", fill="both", expand=True)

# Add vertical scrollbar
scrollbar = tk.Scrollbar(text_frame, command=entry_numbers.yview)
scrollbar.pack(side="right", fill="y")
entry_numbers.config(yscrollcommand=scrollbar.set)

# Decimal Places
tk.Label(input_frame, text="Decimal Places:", font=("Arial", 10), bg="#f0f8ff").pack(anchor="w")
decimal_places = tk.IntVar(value=2)
dp_menu = tk.OptionMenu(input_frame, decimal_places, 0,1,2,3,4,5,6)
dp_menu.pack(anchor="w")

# ---------------- Calculation Frames ----------------
# Median
median_frame = tk.Frame(window, bg="#e6f2ff", bd=2, relief="groove")
median_frame.pack(pady=5, fill="x", padx=10)
tk.Button(median_frame, text="Calculate Median", bg="#add8e6", width=25, command=calc_median).pack(pady=10)

# Quartile
quartile_frame = tk.Frame(window, bg="#e6ffe6", bd=2, relief="groove")
quartile_frame.pack(pady=5, fill="x", padx=10)
tk.Label(quartile_frame, text="Quartile (1, 2, 3):", bg="#e6ffe6").pack()
entry_quartile = tk.Entry(quartile_frame, width=10)
entry_quartile.pack(pady=5)
tk.Button(quartile_frame, text="Calculate Quartile", bg="#90ee90", width=25, command=calc_quartile).pack(pady=5)

# Decile
decile_frame = tk.Frame(window, bg="#fff2cc", bd=2, relief="groove")
decile_frame.pack(pady=5, fill="x", padx=10)
tk.Label(decile_frame, text="Decile (1–9):", bg="#fff2cc").pack()
entry_decile = tk.Entry(decile_frame, width=10)
entry_decile.pack(pady=5)
tk.Button(decile_frame, text="Calculate Decile", bg="#ffeb99", width=25, command=calc_decile).pack(pady=5)

# Percentile
percentile_frame = tk.Frame(window, bg="#ffd6cc", bd=2, relief="groove")
percentile_frame.pack(pady=5, fill="x", padx=10)
tk.Label(percentile_frame, text="Percentile (1–99):", bg="#ffd6cc").pack()
entry_percentile = tk.Entry(percentile_frame, width=10)
entry_percentile.pack(pady=5)
tk.Button(percentile_frame, text="Calculate Percentile", bg="#ff9980", width=25, command=calc_percentile).pack(pady=5)

# Clear All button
tk.Button(window, text="Clear All", bg="#f08080", width=20, command=clear_all).pack(pady=10)

window.mainloop()
uped_Data_median_Quartile_Decile_Percentile.py…]()
