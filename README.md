<h1 align="center">🔐 Python Key Logger</h1>

<p align="center">
  A lightweight keylogger built in Python to capture and log keyboard inputs in real-time.
</p>

<hr>

<h2>📌 Overview</h2>
<p>
This project demonstrates how system-level keyboard listeners work by capturing keystrokes
and storing them in a CSV file along with timestamps. It is intended strictly for 
<strong>educational purposes</strong>.
</p>

<hr>

<h2>⚙️ Features</h2>
<ul>
  <li>⌨️ Real-time keyboard input capture</li>
  <li>🕒 Timestamp logging for each key press</li>
  <li>📁 Output stored in CSV format</li>
  <li>🧠 Supports both normal and special keys</li>
  <li>🔒 Fully local (no data transmission)</li>
</ul>

<hr>

<h2>🛠️ Tech Stack</h2>
<ul>
  <li><strong>Language:</strong> Python</li>
  <li><strong>Library:</strong> pynput</li>
</ul>

<hr>

<h2>📂 Project Structure</h2>

<pre>
Key-Logger/
│── keylogger.py        # Main script
│── word_log.csv        # Output log file
│── README.md           # Documentation
</pre>

<hr>

<h2>🚀 Getting Started</h2>

<h3>1. Clone the Repository</h3>
<pre>
git clone https://github.com/Ritam-23/Key-Logger.git
cd Key-Logger
</pre>

<h3>2. Install Dependencies</h3>
<pre>
pip install pynput
</pre>

<h3>3. Run the Program</h3>
<pre>
python keylogger.py
</pre>

<hr>

<h2>▶️ How It Works</h2>
<ol>
  <li>Initializes a keyboard listener using <code>pynput</code></li>
  <li>Detects every key press event</li>
  <li>Converts the key into readable format</li>
  <li>Appends timestamp and key into <code>word_log.csv</code></li>
</ol>

<hr>

<h2>📄 Sample Output</h2>

<pre>
2026-03-21 12:01:02,a
2026-03-21 12:01:03,b
2026-03-21 12:01:05,Key.space
</pre>

<hr>

<h2>⛔ Stopping the Program</h2>
<p>Press the following key to stop the keylogger:</p>

<pre>ESC</pre>

<hr>

<h2>⚠️ Disclaimer</h2>
<p>
This project is intended for <strong>educational purposes only</strong>.
</p>
<ul>
  <li>Do NOT use on systems without explicit permission</li>
  <li>Unauthorized keylogging is illegal and unethical</li>
  <li>The author is not responsible for misuse</li>
</ul>

<hr>

<h2>📈 Possible Improvements</h2>
<ul>
  <li>Encrypt logged data</li>
  <li>Add GUI interface</li>
  <li>Filter sensitive inputs</li>
  <li>Secure log transmission (for research use)</li>
  <li>Improve log formatting</li>
</ul>

<hr>

<h2>⭐ Support</h2>
<p>
If you found this project useful, consider giving it a star ⭐
</p>