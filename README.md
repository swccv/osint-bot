# osint-bot
from flask import Flask, send_from_directory

app = Flask(__name__)
REPORTS = "reports"

@app.route("/r/<file>")
def report(file):
    return send_from_directory(REPORTS, file)

def run():
    app.run(host="0.0.0.0", port=10000)
