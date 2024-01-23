## Breakdown of each function

**`get_Stats()`**: This function fetches a JSON dataset from a specified URL, processes it, and returns a data frame with specific statistics. It removes some irrelevant columns, converts certain columns to numeric types, and performs date processing. The final dataframe includes player names, rookie status, jersey number, birthdate, height, weight, position, team name, and various gameplay statistics like games played, goals, assists, points for players who have played more than nine (9) games.

**`get_RawStats()`**: This function fetches a JSON dataset from a specified URL, processes it, and returns a data frame with specific statistics. It removes some irrelevant columns, converts certain columns to numeric types, and performs date processing. The final dataframe includes player names, rookie status, jersey number, birthdate, height, weight, position, team name, and various gameplay statistics like games played, goals, assists, points, etc.

**`get_GoalieStats()`**: This function returns a dataframe that consists of the 2023-2024 goalie statistics. The dataframe consists of the common goalie stats.

**`get_SHStats()`**: This function produces "Short Handed" stats. It filters and calculates specific stats like Short Handed Goals (SHG), Assists (SHA), Points (SHPTS), and calculates additional metrics like SHPTS per game and percentage of total points that are Short Handed.

**`get_EVStats()`**: Similar to get_Stats(), but it focuses on "Even Strength" stats. It filters and calculates specific stats like Even Strength Goals (EVG), Assists (EVA), Points (EVPTS), and calculates additional metrics like EVPTS per game and percentage of total points that are even strength.

**`get_DYStats()`**: This function processes data for players who are eligible for the NHL draft this year (DY). It filters players based on their birthdate to include only those eligible for a particular draft year and selects various statistics relevant to scouting and draft considerations.

**`get_RKStats()`**: Focuses on statistics for rookie players. It filters the dataset for rookies and selects relevant statistics for these players, such as goals, assists, points, and game-winning goals.

**`get_Teams()`**: This function extracts distinct team names for the Ontario Hockey League (OHL).

**`get_Schedule()`**: This function creates a data frame that consists of the Date, Game-ID, Time, Home Team, Home Team Goals, Away Team, Away Team Goals. This function will only return the current Ontario Hockey League (OHL) regular season schedule.
