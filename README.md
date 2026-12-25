# 🤖 AI-Powered Location Recommendation Agent

An intelligent location recommendation system built using **Node.js, Google Gemini, Google Places API, Google Distance Matrix API, and BigQuery**.

The application accepts natural-language queries from users, retrieves relevant location information, calculates distances and estimated travel times, and uses Google's Gemini LLM to generate intelligent location recommendations.

Users can explore places such as cafes, restaurants, gyms, parks, museums, and malls through an interactive command-line interface.

---

## 📌 Problem Statement

Finding suitable places based on location, category, and accessibility can be challenging when information is scattered across multiple platforms.

Traditional location searches often provide lists of places without sufficient contextual recommendations or intelligent analysis.

This project addresses that challenge by combining location-based APIs, distance calculations, cloud-based data storage, and a Large Language Model (LLM) to provide more informative and context-aware location recommendations.

---

## ✨ Key Features

- **AI-Powered Recommendations:** Uses Google Gemini to generate intelligent and contextual location recommendations.
- **Location-Based Search:** Retrieves places based on user queries, categories, and specified areas.
- **Google Places Integration:** Fetches real-world location information using Google Places API.
- **Distance Calculation:** Uses Google Distance Matrix API to calculate distances and estimated travel times.
- **BigQuery Integration:** Provides a fallback data source when location results are unavailable through Google Places.
- **Interactive Command-Line Interface:** Allows users to enter natural-language queries.
- **Multiple Categories:** Supports searches for cafes, restaurants, gyms, parks, museums, and malls.
- **Fallback Mechanism:** Uses stored location data when the primary location search does not return results.

---

## 🏗️ System Architecture

The AI Location Recommendation Agent follows a multi-stage workflow.

### Architecture Workflow

```text
             User Query
                 |
                 v
          Query Processing
                 |
                 v
         Category & Area
             Extraction
                 |
                 v
         Google Places API
                 |
          Results Available?
             /       \
           Yes        No
            |          |
            |          v
            |       BigQuery
            |       Fallback
            |          |
            +----+-----+
                 |
                 v
          Distance Matrix API
                 |
                 v
             Gemini AI
                 |
                 v
       Intelligent Analysis
                 |
                 v
        Recommendations
```

### Workflow Explanation

1. **User Input:** Accepts natural-language location queries through the command-line interface.
2. **Query Processing:** Identifies the requested location category and area.
3. **Data Retrieval:** Fetches relevant places using Google Places API.
4. **Fallback Mechanism:** Queries BigQuery when Google Places does not return suitable results.
5. **Distance Calculation:** Uses Google Distance Matrix API to calculate distances and estimated travel times.
6. **AI Processing:** Sends the retrieved information to Google Gemini for intelligent analysis.
7. **Recommendation Output:** Displays relevant location recommendations and AI-generated insights.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Node.js | Backend runtime environment |
| JavaScript | Application development |
| Google Gemini API | AI-powered analysis and recommendations |
| Google Places API | Retrieving location information |
| Google Distance Matrix API | Calculating distances and travel times |
| Google BigQuery | Cloud-based data storage and fallback retrieval |
| Axios | Making HTTP requests |
| dotenv | Managing environment variables |
| readline-sync | Interactive command-line input |

### Development Tools

- Visual Studio Code
- Google Cloud Console
- Google AI Studio
- Git and GitHub
- npm

---

## 📂 Project Structure

```text
AI-Location-Agent/
│
├── index.js
│
├── src/
│   ├── geminiAgent.js
│   ├── places.js
│   ├── agent.js
│   └── tools.js
│
├── .env
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

### File Description

| File | Description |
|---|---|
| `index.js` | Application entry point and command-line interface |
| `geminiAgent.js` | Handles API integration and Gemini-based analysis |
| `places.js` | Contains category mappings and location utilities |
| `agent.js` | Original agent implementation |
| `tools.js` | Original supporting tools |
| `.env` | Stores API credentials and configuration |
| `package.json` | Contains project dependencies and metadata |
| `README.md` | Project documentation |

---

## ⚙️ Installation and Setup

### Prerequisites

Before running the application, ensure you have:

- Node.js (v16 or higher)
- npm or yarn
- Google Cloud account
- Google Gemini API key
- Google Maps API key
- BigQuery access and appropriate authentication
- Internet connection

### Step 1: Clone the Repository

```bash
git clone YOUR_REPOSITORY_URL
cd YOUR_PROJECT_FOLDER
```

Replace the placeholders with your actual GitHub repository URL and project directory.

### Step 2: Create a Google Cloud Project

1. Open Google Cloud Console.
2. Create a new project.
3. Give your project a suitable name.
4. Enable billing if required by the selected APIs.

### Step 3: Enable Required APIs

Navigate to APIs & Services → Library.

Enable the following APIs:

- Places API
- Distance Matrix API
- BigQuery API
- Generative Language API

### Step 4: Generate Google Maps API Key

1. Navigate to APIs & Services → Credentials.
2. Select Create Credentials.
3. Choose API Key.
4. Generate your API key.
5. Restrict the key to the required Google Maps APIs.

This key will be used as `GOOGLE_MAPS_API_KEY`.

### Step 5: Configure BigQuery

1. Open BigQuery in Google Cloud Console.
2. Create a dataset named `workshop_data`.
3. Create a table named `bangalore_places`.

Use the following schema:

```json
[
  {"name": "name", "type": "STRING", "mode": "NULLABLE"},
  {"name": "category", "type": "STRING", "mode": "NULLABLE"},
  {"name": "latitude", "type": "FLOAT64", "mode": "NULLABLE"},
  {"name": "longitude", "type": "FLOAT64", "mode": "NULLABLE"},
  {"name": "area", "type": "STRING", "mode": "NULLABLE"}
]
```

You can insert sample location records containing:

- Place name
- Category
- Latitude
- Longitude
- Area

For example:

| Name | Category | Area |
|---|---|---|
| Third Wave Coffee | Cafe | Indiranagar |
| The Hole in the Wall Cafe | Cafe | Koramangala |
| Cult Fitness | Gym | Indiranagar |
| Lalbagh Botanical Garden | Park | Basavanagudi |
| Cubbon Park | Park | Central Bangalore |

Configure the appropriate Google Cloud authentication and BigQuery permissions for your application.

### Step 6: Configure Gemini API

1. Open Google AI Studio.
2. Generate a Gemini API key.
3. Enable the required API for your Google Cloud project.
4. Store the generated key securely.

This key will be used as `GEMINI_API_KEY`.

### Step 7: Configure Environment Variables

Create a `.env` file in the project root directory.

```env
# Google Cloud Configuration
PROJECT_ID=your-project-id

# BigQuery Configuration
DATASET=workshop_data
TABLE=bangalore_places

# Google Maps Configuration
GOOGLE_MAPS_API_KEY=your-google-maps-api-key

# Gemini Configuration
GEMINI_API_KEY=your-gemini-api-key
GEMINI_API_URL=your-current-gemini-api-endpoint
```

Replace the placeholder values with your actual credentials and configuration.

**Important:** Never upload your `.env` file or expose API keys publicly.

### Step 8: Install Dependencies

Open the terminal in your project directory and execute:

```bash
npm install
```

This installs the dependencies specified in `package.json`.

### Step 9: Run the Application

```bash
node index.js
```

---

## 💻 Usage

After successfully starting the application, you should see an interactive command-line interface.

Example:

```text
AI Location Agent - Bangalore Workshop Edition

Try:
cafes in Indiranagar
gyms in Bangalore
parks in Bangalore
museums
malls

Type "exit" to quit.

Query:
```

### Example Queries

Users can enter queries such as:

```text
cafes in Indiranagar
gyms in Bangalore
parks in Whitefield
restaurants in Koramangala
museums
malls in HSR
```

### Expected Output

The application is designed to display:

- Relevant location recommendations.
- Distance information.
- Estimated travel times.
- AI-generated analysis.
- Contextual insights about the recommended locations.

---

## 🔄 How It Works

The application combines multiple data sources and AI capabilities to generate recommendations.

**1. User Query Processing**

The user enters a natural-language query through the command-line interface.

**2. Location Data Retrieval**

Google Places API retrieves relevant places based on the requested category and location.

**3. BigQuery Fallback**

If the primary search does not return suitable results, the application uses BigQuery as an alternative data source.

**4. Distance and Travel Information**

Google Distance Matrix API provides distance and estimated travel-time information.

**5. AI-Based Analysis**

The retrieved information is passed to Google Gemini, which generates contextual analysis and recommendations.

**6. Final Output**

The application presents the processed location information and AI-generated insights to the user.

---

## 🐛 Troubleshooting

| Error | Possible Solution |
|---|---|
| GOOGLE_MAPS_API_KEY is required | Check the `.env` file and verify the API key. |
| GEMINI_API_KEY is required | Verify the Gemini API key and environment configuration. |
| ProjectNotFound | Check the Google Cloud project ID. |
| UNAUTHENTICATED | Verify API credentials and authentication configuration. |
| No results returned | Check API availability, query format, and BigQuery sample data. |
| BigQuery permission error | Verify authentication and dataset permissions. |

---

## 🔐 Security Considerations

- Store API keys in environment variables.
- Never commit `.env` files to GitHub.
- Restrict API keys to the required services.
- Configure appropriate Google Cloud IAM permissions.
- Monitor API usage and billing.
- Avoid exposing credentials in source code or screenshots.

---

## 🚀 Future Enhancements

Potential improvements include:

- Developing a web-based user interface.
- Adding interactive maps to display recommended locations.
- Supporting personalized recommendations based on user preferences.
- Improving natural-language query understanding.
- Adding more location categories and data sources.
- Implementing caching to reduce repeated API requests.
- Enhancing recommendation ranking using distance, ratings, and user preferences.

---

## 📚 Learning Outcomes

This project provides practical experience in:

- Building Node.js applications.
- Integrating multiple third-party APIs.
- Working with Large Language Models (LLMs).
- Implementing AI-powered recommendation workflows.
- Using Google Cloud services and BigQuery.
- Managing environment variables and API credentials.
- Designing multi-source data retrieval systems.

---

## 📄 License

This project is licensed under the MIT License.

---

## 👩‍💻 Author

Developed as an AI-based location recommendation project using Node.js, Google Cloud services, and Gemini.

**GitHub:** Harshitha123R
