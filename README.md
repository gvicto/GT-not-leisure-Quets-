# Quests for GT: Not Leisure
**Developed by potato2022**

This mod adds **90 new quests** to the GTNH experience:
* **50 quests** related to the Steam Gate.
* **40 quests** regarding Multiblocks (currently covering Bronze and Steam tiers).

---

### ⚠️ Important: Backup Your World
**Ensure your game is not running before proceeding.**
I strongly suggest taking a backup of your instance or testing this on a fresh GTNH instance first. Neither the mod uploader nor the Quest Developer takes responsibility for lost data or corrupted worlds.

> **Note:** GTNH automatically stores world backups inside the `backups` folder within your instance directory.

---

### 🛠 Installation Steps

1.  **Download:** Get the `.rar` file from the GitHub repository.
2.  **Extract:** Extract the contents. (I recommend using **7-Zip** to handle `.rar` files).
3.  **Locate Directory:** Open your instance folder and navigate to:
    `config/betterquesting/DefaultQuests`
4.  **Copy & Overwrite:** Move the extracted files into the `DefaultQuests` folder. When prompted to overwrite `QuestLinesOrder.txt`, select **Yes**.
5.  **Launch:** Start the game.
6.  **Load Quests:** Once you are in your world, open the chat and run the following command:
    ```bash
    /bq_admin defaults load
    ```

The new questline should appear 3rd from the bottom, just above the **"Kill All the Things"** category.

---

### 🌐 Server Instructions
For multiplayer environments, these steps must be performed on **both the server and the client**. 
* **Server-side:** Handles quest completion events.
* **Client-side:** Provides the quest text and interface. 
* Both must match for the mod to function correctly.
