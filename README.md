# IndexRPG

A turn-based RPG made with Electron. It was one of my first projects, so I'm uploading it as it was back then.

Three allies fight three enemies. Each character has health, mana and damage, and those stats are loaded from a SQL Server database through a small API.

## Screenshots

![Battle in the desert](docs/screenshots/battle-desert.png)

<p>
  <img src="docs/screenshots/battle-forest.png" alt="Battle in the forest" width="49%">
  <img src="docs/screenshots/battle-coast.png" alt="Battle on the coast" width="49%">
</p>

## Project structure

| Folder | What it is |
|---|---|
| `IndexElectronRPG/` | The game (Electron, HTML, CSS and JavaScript) |
| `INDEX_RPG_API/` | The API that serves the character stats (ASP.NET Core 8 and Entity Framework) |
| `DDBB.bacpac` | The database, with its data included |

## Requirements

- [Node.js](https://nodejs.org/) and npm
- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- SQL Server (Developer, Express or LocalDB are enough) and a tool to import the database, such as SQL Server Management Studio

## How to run it

The API has to be running before you start a battle, and the database has to exist before you start the API.

### 1. Set up the database

`DDBB.bacpac` already contains the `Character_Stats` table with the characters. You only need to import it into your SQL Server:

1. In SQL Server Management Studio, right-click **Databases** and choose **Import Data-tier Application...**
2. Select `DDBB.bacpac`.
3. Name the new database `DDBBAPI`.

If you prefer the command line, with [sqlpackage](https://learn.microsoft.com/sql/tools/sqlpackage/sqlpackage-download):

```bash
sqlpackage /Action:Import /SourceFile:DDBB.bacpac /TargetConnectionString:"Server=YOUR_INSTANCE;Database=DDBBAPI;Trusted_Connection=True;TrustServerCertificate=True"
```

### 2. Put your own connection string

Open `INDEX_RPG_API/INDEX_RPG_API/appsettings.json` and replace the server name with your SQL Server instance:

```json
"ConnectionStrings": {
  "connection": "Server=XZAPHER;Database=DDBBAPI;Trusted_Connection=true;TrustServerCertificate=true"
}
```

Change `XZAPHER` for yours, for example `localhost`, `.\SQLEXPRESS` or `(localdb)\MSSQLLocalDB`. It uses Windows authentication; if you use a SQL login, replace `Trusted_Connection=true` with `User Id=...;Password=...`.

### 3. Start the API

```bash
cd INDEX_RPG_API/INDEX_RPG_API
dotnet run --launch-profile http
```

It listens on `http://localhost:5054`. You can check it works at `http://localhost:5054/swagger`.

### 4. Start the game

In another terminal:

```bash
cd IndexElectronRPG
npm install
npm start
```

## Changing the API address

The game looks for the API at `http://localhost:5054`. That address is written directly in the code, in `IndexElectronRPG/src/inGame/scripts.js`:

```js
const response = await fetch('http://localhost:5054/api/CharacterStats');
```

If your API runs on another port or machine, change it there. `src/config.json` has the same address, but the game doesn't read it.

## How to play

- On the title screen, press **Enter** to start.
- Pick one of your characters and one enemy, then use the buttons: **Atacar** (costs 15 mana), **Poción de maná** or **poción de vida**.
- Each action ends your turn and the enemies play theirs right after.
- Attacking costs 15 mana. The health potion restores 30% of your maximum health and the mana potion restores 40 mana.
- The enemy AI keeps track of its mana, so draining it can make the enemies lose their turn.
- Press **Esc** to close the game.

## API

The API manages the characters in the database:

| Method | Route |
|---|---|
| `GET` | `/api/CharacterStats` |
| `GET` | `/api/CharacterStats/{id}` |
| `POST` | `/api/CharacterStats` |
| `PUT` | `/api/CharacterStats/{id}` |
| `DELETE` | `/api/CharacterStats/{id}` |

Each character has `id`, `name`, `health`, `mana` and `damage`.

## Notes

This is an old learning project. The code is kept untouched, so the connection string and the API address are hardcoded and there is plenty of room for improvement.
