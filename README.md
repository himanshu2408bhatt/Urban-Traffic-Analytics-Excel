# Urban-Traffic-Analytics-Excel
“Excel-powered traffic analytics: turning raw mobility data into smart urban insights.”(Excel-based urban traffic analytics project using cleaned datasets, VLOOKUP/XLOOKUP, pivot tables, and dashboards. Provides insights on congestion risk, AQI, signal timing efficiency, and smart infrastructure recommendations for sustainable mobility)

## Project Objective
To analyze urban traffic patterns across multiple states and cities using Excel, with the aim of identifying congestion risks, evaluating infrastructure efficiency, and recommending smart mobility solutions.

## Data Preparation
- Cleaned raw traffic dataset (duplicates removed, standardized time slots, normalized city/state names).
- Ensured consistent formats for numerical fields (Vehicle Count, Avg Speed, AQI).
- Added “Clean Date” field for time-series analysis.

##  Analytical Methods
- **VLOOKUP:** Retrieved Metro Availability by Record ID.  
- **HLOOKUP:** Used for transposed data with horizontal header search.  
- **XLOOKUP:** Location → Traffic Level mapping with error handling (“Not Found”).  
- **Pivot Tables:** Summarized traffic levels, vehicle counts, average speeds, accident reports, and public transport usage.  
- **Charts:** Visualized signal timing efficiency, AQI, congestion scores, and festival impacts.

##  Key Insights
- High AQI correlates with lower average speed and higher congestion risk.  
- Poor road conditions increase accident frequency and reduce signal timing efficiency.  
- Metro availability reduces vehicle count (public transport substitution effect).  
- Festivals cause traffic spikes; proactive planning is needed.  

##  Recommendations
- Adaptive signal timing in high-congestion zones.  
- Metro expansion in cities with consistently high vehicle counts.  
- Road maintenance prioritization in accident-prone areas.  
- Public transport promotion during festivals.  
