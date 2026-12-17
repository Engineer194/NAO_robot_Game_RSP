# NAO Robot: Rock, Paper, Scissors 🤖✊✌️✋

An interactive **Rock, Paper, Scissors** game developed for the humanoid robot **NAO** using **Choregraphe 2.1.4**. The game runs entirely in **English**.

## 🎮 How the Game Works

1. **Language & Start:** The robot automatically sets its language to English (`Set Language`) and says *"Rock, Paper, Scissors"* (`Say R. P. S.`) while performing hand gestures (`Hand_Movement`).
2. **Voice Recognition:** NAO listens for the player's spoken choice via the `Speech Reco.` block.
3. **Robot's Move:** If a valid move is heard (`Switch Case Human`), the robot generates a random choice (`Random Int.` -> `Switch Case Robot`: 1 = Rock, 2 = Paper, 3 = Scissors), performs a palm gesture (`Palm move`), and announces its move.
4. **Result & Loop:** The `Game Manage` Python script compares the player's move against the robot's move, announces whether NAO wins, loses, or ties, and loops back for the next round.
5. **Exit:** When the player says **`stop`**, the robot waves (`Wave Hand`), says *"OK Bye"* (`Say OK Bye`), and terminates the program.

## 🗣️ Voice Commands (English Only)

Speak clearly after the robot finishes its prompt:
* **`rock`** — Play Rock
* **`paper`** — Play Paper
* **`scissors`** — Play Scissors
* **`stop`** — End the game

## 📋 Requirements

* **Software:** Aldebaran / SoftBank Robotics **Choregraphe 2.1.4**
* **Hardware:** Physical NAO Robot (V4 / V5) with working microphones and speech recognition *(the virtual robot in Choregraphe does not support live speech recognition)*.

## 🚀 Installation & Usage

1. **Download the project:** Download the full project archive directly from [NAO_Rock_Paper_Scissors.zip](https://github.com).
2. **Extract:** Unzip the downloaded file into a local folder on your computer.
3. **Open in Choregraphe:** Launch **Choregraphe 2.1.4**, go to `File -> Open Project...`, and open the `.pml` file inside the extracted folder.
4. **Connect to NAO:** Connect Choregraphe to your physical NAO robot (`Connection -> Connect to...`).
5. **Run:** Click the green **Play** button in the top toolbar and start playing!

---
*Created for the NAO Humanoid Robot.*
