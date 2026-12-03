# Lab 2: Connect Colab to MongoDB Atlas Free

[Open the connection notebook in Colab](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_14/materials/notebooks/08b_atlas_connection_check.ipynb)

**Goal:** make one successful connection from your notebook to your own Atlas Free cluster. The supplied code checks the connection and access to your practice database. You finish by submitting the small success output and three sentences explaining the connection. The code is supplied; you can focus on understanding the setup.

## What is connecting to what?

```text
Your browser → Colab runs Python → PyMongo sends commands → Atlas runs MongoDB
```

Your notebook contains instructions. **Colab** executes those instructions on a Google computer called a runtime. **PyMongo** is the Python library that communicates with MongoDB. **Atlas** hosts the MongoDB database. Installing PyMongo gives Python the connection library; the database continues running on Atlas.

| Where you run the notebook | Where MongoDB runs | Address Atlas needs to allow |
|---|---|---|
| Colab | Your Atlas cluster | The Colab runtime's public IP |
| Jupyter on your laptop | The same Atlas cluster | Your laptop/network's public IP |
| Jupyter on your laptop | A separately installed local MongoDB server | This is a local-server setup; it does not use Atlas's IP access list |

A local notebook can connect to Atlas too. The notebook's location and the database's location are separate choices. `localhost` means the computer executing the code. In Colab, that is Google's runtime; it does not point to MongoDB on your laptop. This lab uses the Atlas address that begins `mongodb+srv://`.

## 1. Open two tabs and start Colab

1. Open [MongoDB Atlas](https://cloud.mongodb.com/) in one browser tab.
2. Open the [connection notebook](https://colab.research.google.com/github/lolusername/CST4714_DB_admin/blob/main/week_14/materials/notebooks/08b_atlas_connection_check.ipynb) in another tab.
3. In Colab, choose **File → Save a copy in Drive**. Work in that copy.
4. Click **Connect** at the top right of Colab if it is disconnected. That starts the Python runtime. The separate Atlas connection happens in Cell 3 below.

**Why:** you will move between Atlas's settings and the notebook that needs access.

## 2. Locate your existing Free cluster

In Atlas, select the project containing your Week 13 cluster, then open **Clusters** (sometimes grouped under **Database**). Reuse that **Free** cluster. If it is paused, resume it and wait until it is available.

If you have not created a cluster yet, choose **Create** or **Build a Database**, select the **Free** option, choose an available provider and region, and create the cluster. The default cluster name is fine. Wait for creation to finish. This lab needs only the Free tier and does not require loading sample data. [Atlas connection prerequisites](https://www.mongodb.com/docs/atlas/connect-to-database-deployment/)

**Why:** the cluster is the running MongoDB service your notebook will contact. Its name is separate from a database name such as `cst4714_week13`.

## 3. Check your database username and database name

Open **Database & Network Access → Database Users** in your Atlas project. Some layouts label these pages **Database Access** and **Network Access** separately.

Reuse the database user from Week 13 and the database it is allowed to use, normally **cst4714_week13**. You need that database user's username and password. Your Atlas website login lets you manage the project; a database user lets PyMongo access MongoDB. [MongoDB database-user documentation](https://www.mongodb.com/docs/atlas/security-add-mongodb-users/)

If you have no database user yet:

1. Choose **Add New Database User** and password authentication.
2. Choose a database username and a password; keep the password privately.
3. Under privileges, assign the specific database role **readWrite** on **cst4714_week13**, with all collections in that database. This is the practice access used by the course.
4. Save the database user. If the page only offers broad roles and you cannot locate the database-specific option, ask the instructor to check the choice with you.

If you already use a different authorized practice database, keep its name for Cell 3. The connection test only lists collection names; it does not create a database, insert records, or test write permission.

## 4. Run Cell 1: install the connection library

Return to Colab and click the play button beside **Cell 1 — Prepare Python**. Wait for its completion message before continuing. The support code is collapsed; you can leave it collapsed and still run it.

**Why:** a new Colab runtime needs the PyMongo library before Python can communicate with Atlas.

## 5. Run Cell 2 and allow that runtime's address

1. Run **Cell 2 — Find this runtime's IP address**.
2. Copy the displayed address, including **/32**.
3. In Atlas, open this project's **Database & Network Access → IP Access List** (or **Network Access**).
4. Choose **Add IP Address**. Paste the address from Cell 2 into the access-list entry. Use a temporary entry for this class if the option is available, then confirm.
5. Wait until the entry says **Active**.

**Why:** Atlas checks which computer is making the connection. `/32` means one IPv4 address. Colab supplies the address for its runtime. Atlas's **Add Current IP Address** button detects the computer/network using the Atlas webpage, which can be different from the Colab runtime. Paste the Cell 2 address for this lab. [Atlas IP access-list guidance](https://www.mongodb.com/docs/atlas/security/ip-access-list/)

A runtime restart can change its IP. If you restart Colab, rerun Cells 1 and 2 and check the current rule before reconnecting. If the printed rule is Active and connection still fails, use the error table below; an IP lookup is a useful starting check, not proof of every network route.

## 6. Copy the cluster's Python connection string

1. In Atlas, return to your cluster and choose **Connect**.
2. Choose **Drivers**.
3. Select **Python** and a supported **4.x** driver version.
4. Copy just the connection string beginning **mongodb+srv://**. If the sample is surrounded by Python code, copy the string without `uri =` or surrounding quotes.
5. Leave placeholders such as `<db_username>` and `<db_password>` in place. The notebook will ask for those values in hidden prompts and handle special characters in them.

The **connection string**, also called a **URI**, tells PyMongo where to connect and includes database-login information. Paste it only into Cell 3's hidden prompt. [Atlas driver connection steps](https://www.mongodb.com/docs/atlas/driver-connection/)

## 7. Run Cell 3 and read the result

1. In **Cell 3 — Connect and check**, leave `DATABASE_NAME` as `cst4714_week13`, or enter your existing authorized practice database name.
2. Leave **USE_SAVED_SECRET** unchecked for the hidden-prompt route. Run the cell.
3. Paste the Drivers URI into the hidden prompt and press Enter. If username/password placeholders are present, fill the additional hidden prompts with the **database** user's credentials.
4. Wait for the result. A successful run prints:

```text
ATLAS CONNECTION SUCCESS
Server ping: passed
Practice database access: passed
No records were changed.
```

The first check asks the server to respond. The second asks MongoDB to list collections in the selected database, which also checks access to that database. An empty database can pass. The notebook does not print collection names or record contents.

If you already have a Colab Secret named `MONGODB_URI`, you may instead enable its **Notebook access** under the key icon and check **USE_SAVED_SECRET**. A saved complete URI needs correctly encoded credential characters. If the secret cannot be read, the cell offers the hidden prompt.

## 8. Submit the success output and a brief explanation

Submit **one screenshot of the four-line success output, or paste those same four lines into Brightspace after your successful run**. Keep the URI, password, and other credential fields out of the submission. In the same Brightspace entry, answer these three prompts in **one sentence each** (about 60–100 words total is enough):

1. Where is your Python code running, and where is MongoDB running?
2. Why did you add the IP from the Colab cell to Atlas instead of relying on the laptop address?
3. What do the server ping and database-access checks establish? Name one thing these checks have not tested.

Use what happened in your own setup. Submit the output and these three sentences together; no notebook attachment or separate report is needed.

If the connection fails, share only the safe label/class/code printed by the cell so the instructor can help you finish it. A failure message is a troubleshooting result, not a successful connection.

The optional **Cell 4 — Close this connection** releases the notebook's connection when you finish. Atlas and its stored data stay available. To connect again, rerun Cell 3; rerun Cell 2 first if the runtime changed.

## If a step fails

| Label | What to check first |
|---|---|
| `AUTH` / code 18 | The database username and password on **Database Users**. Recopy the Drivers URI with placeholders and use the hidden prompts. |
| `PERMISSION` / code 13 | The selected `DATABASE_NAME` and that database user's role for it. |
| `NETWORK` | The cluster is running; Cell 2's current runtime `/32` rule is Active in the correct Atlas project. |
| `DNS` | The hostname came from this cluster's Drivers URI. Recopy the URI and retry from the current runtime. |
| `URI` or `CONFIGURATION` | Copy the complete `mongodb+srv://` string without Python code or quotes. Leave recognized login placeholders for the prompts. |
| `TLS` | Keep verification enabled and show the safe label to the instructor so the certificate/runtime issue can be checked. |

When you open the incident notebook, run its Setup A–C. It may use a different Colab runtime and IP address, so check the address it prints. Your Atlas cluster and database user can be reused; the new notebook still needs its own connection.
