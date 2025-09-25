# Databsse-Management-System
-- Create the database
CREATE DATABASE IF NOT EXISTS vehicle_parking_db;
USE vehicle_parking_db;

-- Create the users table (for Admins or Staff)
CREATE TABLE IF NOT EXISTS users (
    id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(50) NOT NULL UNIQUE,
    password VARCHAR(50) NOT NULL
);

-- Create the parking_slots table
CREATE TABLE IF NOT EXISTS parking_slots (
    id INT AUTO_INCREMENT PRIMARY KEY,
    slot_number VARCHAR(10) NOT NULL UNIQUE,
    is_occupied BOOLEAN DEFAULT FALSE
);

-- Create the vehicles table
CREATE TABLE IF NOT EXISTS vehicles (
    id INT AUTO_INCREMENT PRIMARY KEY,
    slot_id INT,
    vehicle_number VARCHAR(20) NOT NULL,
    vehicle_type VARCHAR(30),
    entry_time DATETIME,
    exit_time DATETIME,
    fees DECIMAL(10,2),
    FOREIGN KEY (slot_id) REFERENCES parking_slots(id)
);

-- Insert sample users
INSERT INTO users (username, password) VALUES 
('admin', 'admin123');

-- Insert sample parking slots
INSERT INTO parking_slots (slot_number) VALUES
('A1'), ('A2'), ('A3'), ('B1'), ('B2'), ('B3');
import tkinter as tk
from tkinter import messagebox
import mysql.connector
import matplotlib.pyplot as plt
from datetime import datetime

# Database connection
conn = mysql.connector.connect(
    host="localhost",
    user="root",
    password="",
    database="vehicle_parking_db"
)
cursor = conn.cursor()

# Functions
def login():
    username = username_entry.get()
    password = password_entry.get()
    
    cursor.execute("SELECT * FROM users WHERE username=%s AND password=%s", (username, password))
    result = cursor.fetchone()
    
    if result:
        messagebox.showinfo("Login Success", "Welcome, " + username + "!")
        open_dashboard()
    else:
        messagebox.showerror("Login Failed", "Invalid credentials!")

def open_dashboard():
    dashboard = tk.Toplevel(root)
    dashboard.title("Vehicle Parking Dashboard")
    dashboard.geometry("600x400")

    tk.Label(dashboard, text="Parking Management", font=("Arial", 20)).pack(pady=10)

    tk.Button(dashboard, text="Vehicle Entry", command=vehicle_entry_window).pack(pady=5)
    tk.Button(dashboard, text="Vehicle Exit", command=vehicle_exit_window).pack(pady=5)
    tk.Button(dashboard, text="Show Reports", command=show_reports).pack(pady=5)

def vehicle_entry_window():
    entry_win = tk.Toplevel(root)
    entry_win.title("Vehicle Entry")
    entry_win.geometry("400x300")

    tk.Label(entry_win, text="Vehicle Number").pack()
    vehicle_number_entry = tk.Entry(entry_win)
    vehicle_number_entry.pack()

    tk.Label(entry_win, text="Vehicle Type").pack()
    vehicle_type_entry = tk.Entry(entry_win)
    vehicle_type_entry.pack()

    def save_entry():
        vehicle_number = vehicle_number_entry.get()
        vehicle_type = vehicle_type_entry.get()

        cursor.execute("SELECT id FROM parking_slots WHERE is_occupied=0 LIMIT 1")
        slot = cursor.fetchone()
        
        if slot:
            slot_id = slot[0]
            now = datetime.now()
            cursor.execute(
                "INSERT INTO vehicles (slot_id, vehicle_number, vehicle_type, entry_time) VALUES (%s, %s, %s, %s)",
                (slot_id, vehicle_number, vehicle_type, now)
            )
            cursor.execute(
                "UPDATE parking_slots SET is_occupied=1 WHERE id=%s", (slot_id,)
            )
            conn.commit()
            messagebox.showinfo("Success", "Vehicle parked successfully!")
            entry_win.destroy()
        else:
            messagebox.showerror("Error", "No available parking slots!")

    tk.Button(entry_win, text="Submit", command=save_entry).pack(pady=10)

def vehicle_exit_window():
    exit_win = tk.Toplevel(root)
    exit_win.title("Vehicle Exit")
    exit_win.geometry("400x300")

    tk.Label(exit_win, text="Vehicle Number").pack()
    vehicle_number_exit = tk.Entry(exit_win)
    vehicle_number_exit.pack()

    def process_exit():
        vehicle_number = vehicle_number_exit.get()
        now = datetime.now()

        cursor.execute("SELECT id, slot_id, entry_time FROM vehicles WHERE vehicle_number=%s AND exit_time IS NULL", (vehicle_number,))
        vehicle = cursor.fetchone()

        if vehicle:
            vehicle_id, slot_id, entry_time = vehicle
            duration_hours = (now - entry_time).total_seconds() / 3600
            fee = round(duration_hours * 20, 2)  # ₹20 per hour

            cursor.execute(
                "UPDATE vehicles SET exit_time=%s, fees=%s WHERE id=%s",
                (now, fee, vehicle_id)
            )
            cursor.execute(
                "UPDATE parking_slots SET is_occupied=0 WHERE id=%s", (slot_id,)
            )
            conn.commit()
            messagebox.showinfo("Success", f"Vehicle exited. Parking Fee: ₹{fee}")
            exit_win.destroy()
        else:
            messagebox.showerror("Error", "Vehicle not found or already exited.")

    tk.Button(exit_win, text="Submit", command=process_exit).pack(pady=10)

def show_reports():
    cursor.execute("SELECT COUNT(*) FROM vehicles WHERE exit_time IS NULL")
    active_vehicles = cursor.fetchone()[0]

    cursor.execute("SELECT COUNT(*) FROM vehicles WHERE exit_time IS NOT NULL")
    completed_vehicles = cursor.fetchone()[0]

    cursor.execute("SELECT SUM(fees) FROM vehicles")
    total_revenue = cursor.fetchone()[0] or 0

    labels = ['Active Vehicles', 'Exited Vehicles']
    values = [active_vehicles, completed_vehicles]

    fig, ax = plt.subplots()
    ax.bar(labels, values, color=['green', 'blue'])
    plt.title(f"Total Revenue: ₹{total_revenue}")
    plt.ylabel("Number of Vehicles")
    plt.show()

# GUI Window
root = tk.Tk()
root.title("Vehicle Parking Login")
root.geometry("400x300")

tk.Label(root, text="Vehicle Parking System", font=("Arial", 20)).pack(pady=20)

tk.Label(root, text="Username").pack()
username_entry = tk.Entry(root)
username_entry.pack()

tk.Label(root, text="Password").pack()
password_entry = tk.Entry(root, show="*")
password_entry.pack()

tk.Button(root, text="Login", command=login).pack(pady=20)

root.mainloop()
