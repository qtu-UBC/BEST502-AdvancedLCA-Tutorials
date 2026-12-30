# 🛠️ Fuel LCA Model: Setup Before Class

Complete this setup before the Canada Fuel LCA class, so we can spend class time on modeling. **Stop after Step 4.** We will do the rest of the [tutorial](FuelLCAModel_tutorials.md) together.

**You will submit:** one screenshot on Canvas (ungraded). The due date is on Canvas.

[Video 1](https://www.youtube.com/watch?v=pamF7GONNXk) shows the same steps. You only need 5:44–12:29.

---

## Step 1: Install openLCA

→ *Video 1 (5:44–7:25)*

- Install openLCA **2.0 or higher** from [openlca.org/download](https://www.openlca.org/download/).
- Already have openLCA 2 from an earlier class? Skip to Step 2.

## Step 2: Download the database

- Download [Fuel_LCA_Model_Database_August2024.zip](https://github.com/qtu-UBC/BEST502-AdvancedLCA-Tutorials/raw/main/tutorials/FuelLCAModel/database/Fuel_LCA_Model_Database_August2024.zip) (about 2 MB).
- **Do not unzip it.** openLCA needs the `.zip` file.
- **Mac users:** Safari may unzip the file for you. If you see a folder instead of a `.zip` file, download it again with another browser, such as Chrome or Firefox.

## Step 3: Create an empty database

→ *Video 1 (8:04–9:16)*

1. In openLCA, select **Database > New database**.
2. Name it `FUEL_LCA_MODEL`.
3. Under **Database content**, select **Empty database**. This is important: the other options add data that you don't need here.
4. Click **Finish**.

## Step 4: Import the Fuel LCA Model

→ *Video 1 (9:16–12:29)*

1. Right-click your new database and select **Import > File**.
2. Choose the `.zip` file from Step 2 and click **Open**.
3. Select **Overwrite all existing data sets**, then click **Finish**.
4. Wait for the import to finish.

---

## ✅ Check your setup and take the screenshot

In the navigation panel on the left:

1. Open **Processes**. You should see two folders: **Data Library** and **Fuel Pathways**.
2. Open **Indicators and parameters**, then **Impact assessment methods**. You should see **FuelLCAModelLCIA_AR5** and **FuelLCAModelLCIA_AR6**.

Take **one screenshot** that shows your database name, the two process folders and the two methods. Submit it on Canvas.

---

## 🧰 If you get stuck

| Problem | Fix |
| --- | --- |
| The `.zip` file turned into a folder | Your browser unzipped it. Download it again with another browser. |
| You can't select the file when importing | Check that it ends in `.zip` and has not been unzipped. |
| The database is still empty after the import | Double-click the database to open it, then repeat Step 4. |
| You see many extra folders under **Processes** | The database was probably not empty. Repeat Steps 3 and 4 with a new, empty database. |
| openLCA asks to update an old database | You have an older database from openLCA 1. Leave it alone and create a new one in Step 3. |
| It still doesn't work | Post on the Canvas discussion board. Say which step you are on, and include a screenshot of the error. |

**If you can't finish in time,** submit a screenshot of the step where you got stuck. We will help you before or at the start of class.

---

*Steps follow the Government of Canada's [Fuel LCA Model User Manual](https://www.canada.ca/en/environment-climate-change/services/managing-pollution/fuel-life-cycle-assessment-model/user-manual.html) and the [openLCA 2 manual](https://greendelta.github.io/openLCA2-manual/).*
