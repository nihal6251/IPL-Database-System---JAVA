# IPL Player Database System

A comprehensive JavaFX-based desktop application for managing IPL (Indian Premier League) player information with advanced search capabilities, team management, and a player marketplace system.

## 🏏 Overview

The IPL Player Database System is a full-featured application designed to manage cricket player data for the Indian Premier League. It provides an intuitive graphical interface for viewing, searching, adding, and managing player information across all IPL teams.

## ✨ Key Features

### 🏟️ Team Management
- **Individual Team Dashboards**: Dedicated interfaces for all IPL teams including:
  - Chennai Super Kings (CSK)
  - Kolkata Knight Riders (KKR)
  - Royal Challengers Bangalore (RCB)
  - Gujarat Titans (GT)
  - Punjab Kings (PK)
  - Delhi Capitals (DC)
  - Mumbai Indians (MI)
  - Rajasthan Royals (RR)
  - Lucknow Super Giants (LSG)

### 👤 Player Management
- **Add New Players**: Complete player registration with validation
- **Player Profiles**: Comprehensive player information including:
  - Name, Country, Age, Height
  - Position (Batsman, Bowler, Wicket-keeper, All-rounder)
  - Jersey Number, Weekly Salary
  - Club Affiliation
  - Player Images

### 🔍 Advanced Search System
- **Search by Player Name**: Find specific players instantly
- **Search by Club and Country**: Filter players by team and nationality
- **Search by Position**: Find players by their playing role
- **Search by Salary Range**: Filter players within salary brackets
- **Country-wise Player Count**: Statistical analysis of player distribution
- **Maximum Age/Height/Salary Queries**: Find players with extreme values

### 🛒 Player Marketplace
- **Player Trading System**: Buy and sell players between teams
- **Network-based Communication**: Client-server architecture for real-time marketplace updates
- **Multi-team Marketplace**: Each team has access to a shared marketplace

### 📊 Statistics & Analytics
- **Country-wise Player Distribution**: View player count by nationality
- **Salary Range Analysis**: Analyze salary distributions across countries
- **Team-specific Statistics**: View detailed team rosters and player information

## 🛠️ Technology Stack

- **Frontend**: JavaFX 17.0.6
- **Backend**: Java 17+ with Maven
- **Networking**: Socket-based client-server communication
- **Data Persistence**: File-based storage system
- **UI Framework**: FXML with CSS styling
- **Build Tool**: Maven
- **Testing**: JUnit 5.10.2

## 📋 Prerequisites

- **Java Development Kit (JDK) 17 or higher**
- **Maven 3.6+**
- **JavaFX SDK 17.0.6** (included as dependency)
- **Minimum 4GB RAM**
- **Windows/macOS/Linux** compatible

## 🚀 Getting Started

### Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/nihal6251/IPL-Database-System---JAVA.git
   cd "IPL-Database-System---JAVA/JAVA Project - IPL Player Database System"
   ```

2. **Install Dependencies**
   ```bash
   ./mvnw clean install
   ```

3. **Run the Application**
   ```bash
   ./mvnw javafx:run
   ```

### Alternative Running Methods

**Using Maven Wrapper (Windows)**
```cmd
mvnw.cmd clean javafx:run
```

**Using Java directly**
```bash
java --module-path /path/to/javafx/lib --add-modules javafx.controls,javafx.fxml,javafx.media -cp target/classes com.example.main.mainApplication
```

## 📁 Project Structure

```
src/
├── main/
│   ├── java/
│   │   ├── com/example/main/
│   │   │   ├── mainApplication.java          # Main application entry point
│   │   │   ├── Home.java                     # Home screen controller
│   │   │   ├── Login.java                    # Login screen controller
│   │   │   ├── menu.java                     # Main menu controller
│   │   │   ├── Addplayer.java               # Add player functionality
│   │   │   ├── Searchplayer.java            # Search functionality
│   │   │   ├── [Team].java                  # Team-specific controllers (CSK, KKR, etc.)
│   │   │   ├── [Team]addplayer.java         # Team-specific add player controllers
│   │   │   ├── [Team]marketplace.java       # Team-specific marketplace controllers
│   │   │   ├── Myfiles/
│   │   │   │   ├── Player.java              # Player model class
│   │   │   │   ├── DatabaseSystem.java      # Core database system
│   │   │   │   ├── Manage.java              # File I/O operations
│   │   │   │   └── Operation.java           # Search and query operations
│   │   │   └── server/
│   │   │       └── MarketplaceServer.java   # Network server for marketplace
│   │   └── utils/
│   │       └── NetworkMessage.java          # Network communication utilities
│   └── resources/
│       └── com/example/main/
│           ├── *.fxml                       # UI layout files
│           ├── css/                         # Stylesheets
│           ├── images/                      # Player and UI images
│           ├── mp3/                         # Audio files
│           └── Myfiles/
│               └── players.txt              # Player data file
```

## 🎮 Usage Guide

### Starting the Application

1. Launch the application using one of the methods above
2. The home screen will appear with the IPL logo and team navigation
3. Click on any team logo to access team-specific features

### Adding a New Player

1. Navigate to any team dashboard
2. Click "Add Player" button
3. Fill in the required information:
   - Player Name (no digits allowed)
   - Country (no digits allowed)
   - Age (positive integer)
   - Height (in meters, e.g., 1.75)
   - Position (Batsman/Bowler/Wicket-keeper/All-rounder)
   - Jersey Number (unique positive integer)
   - Weekly Salary (positive number)
4. Optionally upload a player image
5. Click "Done" to save the player

### Searching for Players

1. From the main menu, select "Search Player"
2. Choose from available search options:
   - **By Player Name**: Enter exact or partial name
   - **By Club and Country**: Select team and nationality filters
   - **By Position**: Filter by playing role
   - **By Salary Range**: Set minimum and maximum salary bounds
   - **Country-wise Count**: View statistical distribution

### Using the Marketplace

1. Go to any team dashboard
2. Click "Marketplace" to view available players
3. Browse players from other teams
4. Click "Buy Player" to add them to your team
5. Use "Sell Player" from your team roster to make players available

### Starting the Marketplace Server

For networked marketplace functionality:

```bash
java -cp target/classes server.MarketplaceServer
```

The server runs on port 12345 by default.

## 🔧 Configuration

### Player Data File Format

Players are stored in `src/main/java/com/example/main/Myfiles/players.txt` with the following CSV format:
```
Name,Country,Age,Height,Club,Position,JerseyNumber,WeeklySalary
```

Example:
```
Virat Kohli,India,35,1.75,Royal Challengers Bangalore,Batsman,18,17000000
MS Dhoni,India,42,1.80,Chennai Super Kings,Wicketkeeper,7,15000000
```

### Team Color Schemes

Each team has its own color scheme defined in the CSS files:
- **CSK**: Yellow (#f2c94c)
- **KKR**: Purple (#3f2459)
- **RCB**: Red and Gold
- **GT**: Blue and Gold
- **PK**: Red (#a40811)

## 🏗️ Architecture

### Design Patterns Used

- **MVC Pattern**: Separation of Model (Player, DatabaseSystem), View (FXML), and Controller classes
- **Singleton Pattern**: DatabaseSystem maintains a single instance of player data
- **Observer Pattern**: UI updates based on data changes
- **Factory Pattern**: Dynamic creation of team-specific controllers

### Core Components

1. **DatabaseSystem**: Central data management
2. **Player Model**: Encapsulates player attributes and behavior
3. **Operation Class**: Handles all search and query operations
4. **Manage Class**: File I/O and data persistence
5. **NetworkMessage**: Handles client-server communication
6. **MarketplaceServer**: Manages player trading between teams

## 🧪 Testing

Run tests using Maven:
```bash
./mvnw test
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 🐛 Known Issues

- Player images must be manually added to the resources/images folder
- Jersey numbers should be unique within each team (validation pending)
- Marketplace server needs to be started separately for trading functionality

## 🔮 Future Enhancements

- [ ] Database integration (MySQL/PostgreSQL)
- [ ] Player statistics tracking (runs, wickets, etc.)
- [ ] Match scheduling and results
- [ ] Advanced analytics and reports
- [ ] Web-based interface
- [ ] Mobile application
- [ ] Real-time player performance updates
- [ ] Player contract management
- [ ] Injury tracking system

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 👥 Authors

- **Nihal** - *Initial work* - [nihal6251](https://github.com/nihal6251)

## 🙏 Acknowledgments

- Indian Premier League for inspiration
- JavaFX community for excellent documentation
- OpenJFX team for the framework
- All contributors and testers

## 📞 Support

If you encounter any issues or have questions:

1. Check the [Issues](https://github.com/nihal6251/IPL-Database-System---JAVA/issues) section
2. Create a new issue with detailed description
3. Contact the maintainer through GitHub

---

**Enjoy managing your IPL team! 🏆**
