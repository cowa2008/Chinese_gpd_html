# Chinese Economic Data Visualization Suite

A comprehensive collection of interactive HTML visualizations displaying China's key economic indicators and trends.

## 📊 Available Visualizations

### 1. **GDP Data Visualization** (`china_gdp_data.html`)
- Clean, responsive visualization of China's GDP data (2019-2023)
- Interactive data tables and bar charts
- Key economic statistics and trend analysis

### 2. **Interactive GDP Slideshow** (`china_gdp_slideshow.html`)
- 5-slide presentation with rich animations
- Detailed GDP analysis including COVID-19 impact
- Future outlook and development projections
- Keyboard and mouse navigation

### 3. **Real-time Economic Dashboard** (`china_economic_dashboard.html`) ⭐ **NEW**
- **8-page comprehensive economic data dashboard**
- **Real-time data update capabilities**
- **Multi-indicator analysis**: GDP, CPI, PPI, Social Financing
- **AI-powered prediction models**
- **API integration framework**

## 🚀 New Dashboard Features

### Real-time Data Updates
- **Automatic refresh** every 5 minutes
- **Manual update controls** with loading indicators
- **WebSocket support** for live data streaming
- **API integration** ready for real data sources

### Comprehensive Economic Indicators
- **GDP Analysis**: Total, growth rates, per capita, quarterly trends
- **CPI (Consumer Price Index)**: Overall and sectoral price analysis
- **PPI (Producer Price Index)**: Industrial price trends and sector breakdown
- **Social Financing**: Money supply, credit structure, and liquidity analysis

### Advanced Visualizations
- **Interactive charts** with hover effects and animations
- **Correlation analysis** between different economic indicators
- **Trend predictions** using AI modeling
- **Data quality monitoring** and API status tracking

### Enhanced User Experience
- **8-slide navigation** with smooth transitions
- **Responsive design** for all device sizes
- **Keyboard shortcuts** (Arrow keys, R for refresh)
- **Real-time status indicators** and update notifications

## 📱 Usage

### Quick Start
```bash
# Clone the repository
git clone https://github.com/cowa2008/Chinese_gpd_html.git

# Open any visualization in your browser
open china_gdp_data.html          # Basic GDP visualization
open china_gdp_slideshow.html     # Interactive slideshow
open china_economic_dashboard.html # Real-time dashboard
```

### API Integration (Optional)
For real-time data, configure API endpoints in the dashboard:
```javascript
// Example API configuration
const apiConfig = {
  gdp_api: "https://data.stats.gov.cn/api/gdp",
  cpi_api: "https://data.stats.gov.cn/api/cpi",
  ppi_api: "https://data.stats.gov.cn/api/ppi",
  financing_api: "https://www.pbc.gov.cn/api/financing"
};
```

## 📊 Data Coverage

### Economic Indicators Included
- **GDP**: $14.34T → $17.96T (2019-2023), +25.3% total growth
- **CPI**: Current 2.1%, with sectoral breakdown and trends
- **PPI**: Current -1.3%, industrial price analysis
- **Social Financing**: 32.7T yuan total, 10.8% YoY growth

### Key Economic Insights
- COVID-19 impact analysis (2020: 2.2% growth → 2021: 8.1% recovery)
- Inflation trends and price stability measures
- Credit market dynamics and monetary policy effects
- Per capita income growth: $10,261 → $12,780 (+24.6%)

## 🛠 Technology Stack

### Frontend
- **Pure HTML5, CSS3, JavaScript** - No external dependencies
- **Responsive design** - Mobile-first approach
- **CSS Grid & Flexbox** - Modern layout systems
- **CSS Animations** - Smooth transitions and effects

### Data Architecture
- **Modular design** - Easy to extend with new indicators
- **JSON data structure** - Standardized data format
- **WebSocket ready** - Real-time data streaming support
- **API abstraction layer** - Multiple data source integration

### Browser Compatibility
- ✅ Chrome 60+
- ✅ Firefox 55+
- ✅ Safari 12+
- ✅ Edge 79+

## 🔄 Version History

- **v0.2** (Current) - Added real-time dashboard with CPI, PPI, Social Financing
- **v0.1** - Initial GDP visualization and slideshow

---
*Data sources: National Bureau of Statistics of China, People's Bank of China*