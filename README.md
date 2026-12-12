# Premier League Standings ETL

A Python ETL pipeline that extracts Premier League standings from the
API-Football API, transforms the data, and loads it into a MySQL table
using an upsert, so rerunning it updates existing rows instead of
creating duplicates.

## Project Overview
- **Extract:** request standings from the API (league 39, season 2024)
- **Transform:** clean the JSON response into one tuple per team
  (position, team, played, won, draw, lost, goals, points, form)
- **Load:** insert into MySQL with `ON DUPLICATE KEY UPDATE`
  (unique key: `season` + `team_id`)

## Tech Stack
- Python
- pandas, requests
- MySQL (mysql-connector-python)
- python-dotenv

## Project Structure
- `main.ipynb`: the ETL walkthrough
- `schema.sql`: the `CREATE TABLE` statement
- `requirements.txt`: Python libraries
- `.env.example`: template for the settings you need
- `.gitignore`: keeps `.env` private

## Setup
1. Clone the repo:
   `git clone https://github.com/<nandurkar-arpit>/Premier-League-Standings--.git`
2. Install libraries:
   `pip install -r requirements.txt`
3. Copy `.env.example` to `.env` and fill in your API key and
   MySQL details.
4. Create the table by running `schema.sql` in MySQL.
5. Open `main.ipynb` and run the cells in order.

## MySQL queries and Output
![Step 1](assets/1.png)
![Step 2](assets/2.png)
![Step 3](assets/3.png)
![Step 4](assets/4.png)

## Notes
- The upsert makes the script safe to rerun. Existing rows are updated
  and new rows are inserted.
- The API updates standings after each match, so running once a day is enough.

## Author
Arpit Nandurkar
