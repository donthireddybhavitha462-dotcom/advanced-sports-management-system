# ===============================
# Advanced Sports Management System
# ===============================

teams = {}
players = {}
coaches = {}
matches = []

# -------------------------------
# Register Team
# -------------------------------
def register_team():
    team = input("Enter Team Name: ")

    if team in teams:
        print("Team already exists.")
        return

    coach = input("Enter Coach Name: ")

    teams[team] = {
        "Coach": coach,
        "Played": 0,
        "Won": 0,
        "Lost": 0,
        "Draw": 0,
        "Goals": 0,
        "Against": 0,
        "Points": 0
    }

    coaches[coach] = team

    print("Team Registered Successfully.")

# -------------------------------
# Register Player
# -------------------------------
def register_player():

    if len(teams) == 0:
        print("Register a team first.")
        return

    name = input("Player Name: ")
    age = int(input("Age: "))
    team = input("Team Name: ")
    position = input("Position: ")

    if team not in teams:
        print("Team not found.")
        return

    players[name] = {
        "Age": age,
        "Team": team,
        "Position": position,
        "Goals": 0,
        "Matches": 0
    }

    print("Player Registered Successfully.")

# -------------------------------
# View Teams
# -------------------------------
def view_teams():

    print("\n========== TEAM DETAILS ==========")

    if len(teams) == 0:
        print("No teams available.")
        return

    for team,data in teams.items():

        print("-----------------------------------")
        print("Team :",team)
        print("Coach :",data["Coach"])
        print("Played :",data["Played"])
        print("Won :",data["Won"])
        print("Lost :",data["Lost"])
        print("Draw :",data["Draw"])
        print("Goals :",data["Goals"])
        print("Points :",data["Points"])

# -------------------------------
# View Players
# -------------------------------
def view_players():

    print("\n========== PLAYERS ==========")

    if len(players)==0:
        print("No Players Registered")
        return

    for name,data in players.items():

        print("--------------------------------")
        print("Name :",name)
        print("Age :",data["Age"])
        print("Team :",data["Team"])
        print("Position :",data["Position"])
        print("Goals :",data["Goals"])
        print("Matches :",data["Matches"])

# -------------------------------
# Schedule Match
# -------------------------------
def schedule_match():

    t1=input("Team 1 : ")
    t2=input("Team 2 : ")

    if t1 not in teams or t2 not in teams:
        print("Invalid Team.")
        return

    date=input("Match Date : ")

    matches.append({
        "Team1":t1,
        "Team2":t2,
        "Date":date,
        "Played":False
    })

    print("Match Scheduled Successfully.")

# -------------------------------
# View Schedule
# -------------------------------
def view_schedule():

    print("\n====== MATCH SCHEDULE ======")

    if len(matches)==0:
        print("No Matches.")
        return

    for i,m in enumerate(matches):

        print(i+1,
              m["Team1"],
              "VS",
              m["Team2"],
              "|",
              m["Date"],
              "| Played:",
              m["Played"])

# -------------------------------
# Record Match
# -------------------------------
def record_match():

    view_schedule()

    if len(matches)==0:
        return

    num=int(input("Select Match Number : "))-1

    if num<0 or num>=len(matches):
        print("Invalid.")
        return

    match=matches[num]

    if match["Played"]:
        print("Already Recorded.")
        return

    t1=match["Team1"]
    t2=match["Team2"]

    s1=int(input(t1+" Score : "))
    s2=int(input(t2+" Score : "))

    teams[t1]["Played"]+=1
    teams[t2]["Played"]+=1

    teams[t1]["Goals"]+=s1
    teams[t2]["Goals"]+=s2

    teams[t1]["Against"]+=s2
    teams[t2]["Against"]+=s1

    if s1>s2:

        teams[t1]["Won"]+=1
        teams[t2]["Lost"]+=1

        teams[t1]["Points"]+=3

    elif s2>s1:

        teams[t2]["Won"]+=1
        teams[t1]["Lost"]+=1

        teams[t2]["Points"]+=3

    else:

        teams[t1]["Draw"]+=1
        teams[t2]["Draw"]+=1

        teams[t1]["Points"]+=1
        teams[t2]["Points"]+=1

    match["Played"]=True

    print("Result Saved Successfully.")

# -------------------------------
# Update Goal Scorer
# -------------------------------
def goal_scorer():

    name=input("Player Name : ")

    if name not in players:
        print("Player Not Found")
        return

    goals=int(input("Goals Scored : "))

    players[name]["Goals"]+=goals
    players[name]["Matches"]+=1

    print("Player Statistics Updated.")

# -------------------------------
# Points Table
# -------------------------------
def points_table():

    print("\n============== POINTS TABLE ==============")

    print("{:<15}{:<5}{:<5}{:<5}{:<5}{:<7}".format(
        "Team","P","W","L","D","Pts"))

    ranking=sorted(
        teams.items(),
        key=lambda x:x[1]["Points"],
        reverse=True)

    for team,data in ranking:

        print("{:<15}{:<5}{:<5}{:<5}{:<5}{:<7}".format(
            team,
            data["Played"],
            data["Won"],
            data["Lost"],
            data["Draw"],
            data["Points"]))

# -------------------------------
# Best Goal Scorer
# -------------------------------
def top_scorer():

    if len(players)==0:
        print("No Players.")
        return

    best=max(players,key=lambda x:players[x]["Goals"])

    print("\nTop Scorer :",best)
    print("Goals :",players[best]["Goals"])

# -------------------------------
# Tournament Winner
# -------------------------------
def winner():

    if len(teams)==0:
        print("No Teams.")
        return

    best=max(teams,key=lambda x:teams[x]["Points"])

    print("\nTournament Champion :",best)
    print("Points :",teams[best]["Points"])

# -------------------------------
# Main Menu
# -------------------------------
while True:

    print("\n==============================")
    print(" SPORTS MANAGEMENT SYSTEM")
    print("==============================")
    print("1.Register Team")
    print("2.Register Player")
    print("3.View Teams")
    print("4.View Players")
    print("5.Schedule Match")
    print("6.View Match Schedule")
    print("7.Record Match Result")
    print("8.Update Goal Scorer")
    print("9.Points Table")
    print("10.Top Scorer")
    print("11.Tournament Winner")
    print("12.Exit")

    choice=input("Enter Choice : ")

    if choice=="1":
        register_team()

    elif choice=="2":
        register_player()

    elif choice=="3":
        view_teams()

    elif choice=="4":
        view_players()

    elif choice=="5":
        schedule_match()

    elif choice=="6":
        view_schedule()

    elif choice=="7":
        record_match()

    elif choice=="8":
        goal_scorer()

    elif choice=="9":
        points_table()

    elif choice=="10":
        top_scorer()

    elif choice=="11":
        winner()

    elif choice=="12":
        print("Thank You For Using Sports Management System")
        break

    else:
        print("Invalid Choice")
