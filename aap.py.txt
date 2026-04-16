from flask import Flask, render_template_string, request, redirect, send_file
import sqlite3
from datetime import datetime
import csv

app = Flask(__name__)

# Login credentials
USERNAME = "admin"
PASSWORD = "1234"

# Employees
employees = {
    "GHPL0051": "GYANENDRA KC (REST.INCH.)",
    "GHPL0054": "SONU SUNAR (CAPTAIN)",
    "GHPL0056": "PRAKARH RAWAT (CAPTAIN)"
}

# DB setup
conn = sqlite3.connect("attendance.db", check_same_thread=False)
cur = conn.cursor()
cur.execute("""CREATE TABLE IF NOT EXISTS attendance (
    emp_id TEXT, name TEXT, action TEXT, time TEXT, overtime REAL
)""")

punch_in_time = {}

# LOGIN PAGE
@app.route("/", methods=["GET","POST"])
def login():
    if request.method == "POST":
        if request.form["user"] == USERNAME and request.form["pass"] == PASSWORD:
            return redirect("/dashboard")
    return '''
    <h2>Login</h2>
    <form method="POST">
    Username: <input name="user"><br>
    Password: <input type="password" name="pass"><br>
    <button>Login</button>
    </form>
    '''

# DASHBOARD
@app.route("/dashboard", methods=["GET","POST"])
def dashboard():
    msg = ""
    if request.method == "POST":
        emp_id = request.form["emp_id"]
        action = request.form["action"]
        now = datetime.now()

        name = employees.get(emp_id, "")

        if action == "IN":
            punch_in_time[emp_id] = now
            overtime = 0
        else:
            in_time = punch_in_time.get(emp_id, now)
            hours = (now - in_time).seconds / 3600
            overtime = max(0, hours - 10)

        cur.execute("INSERT INTO attendance VALUES (?,?,?,?,?)",
                    (emp_id, name, action, now.strftime("%Y-%m-%d %H:%M:%S"), overtime))
        conn.commit()

        msg = f"{action} done for {name}"

    data = cur.execute("SELECT * FROM attendance").fetchall()

    return render_template_string("""
    <h2>Attendance System</h2>

    <form method="POST">
    <select name="emp_id">
    {% for id, name in employees.items() %}
    <option value="{{id}}">{{id}} - {{name}}</option>
    {% endfor %}
    </select>

    <button name="action" value="IN">Punch In</button>
    <button name="action" value="OUT">Punch Out</button>
    </form>

    <p>{{msg}}</p>

    <a href="/download">Download Report</a>

    <h3>Records</h3>
    <table border=1>
    <tr><th>ID</th><th>Name</th><th>Action</th><th>Time</th><th>Overtime</th></tr>
    {% for r in data %}
    <tr>
    <td>{{r[0]}}</td><td>{{r[1]}}</td><td>{{r[2]}}</td><td>{{r[3]}}</td><td>{{r[4]}}</td>
    </tr>
    {% endfor %}
    </table>
    """, employees=employees, data=data, msg=msg)

# DOWNLOAD CSV
@app.route("/download")
def download():
    file = "report.csv"
    data = cur.execute("SELECT * FROM attendance").fetchall()

    with open(file, "w", newline="") as f:
        writer = csv.writer(f)
        writer.writerow(["ID","Name","Action","Time","Overtime"])
        writer.writerows(data)

    return send_file(file, as_attachment=True)

import os
port = int(os.environ.get("PORT", 10000))
app.run(host="0.0.0.0", port=port)