# Elastic Stack (ELK) & KQL Investigation Guide

## 1. Elastic Stack Overview & Architecture

Originally built for large-scale search, analytics, and performance monitoring, the **Elastic Stack (ELK)** is widely used by SOC teams as a SIEM and log-investigation platform. As a SOC analyst, your main focus is querying, filtering, and visualizing data in the front end rather than administering backend cluster internals.

### Core ELK Components

- **Beats:** Lightweight host-based data shippers that collect specific log streams (e.g., `Winlogbeat` for Windows event logs, `Packetbeat` for network traffic flows) and send them forward.
- **Logstash:** Data processing pipeline split into three blocks—**Input** (where data comes from), **Filter** (parsing and normalizing fields), and **Output** (where processed data is sent, such as Elasticsearch, Kibana, files, or listening ports).
- **Elasticsearch:** Full-text search and analytics engine storing JSON documents, correlating data, and exposing a RESTful API.
- **Kibana:** Web-based visualization and investigation interface connected to Elasticsearch for exploring logs, building charts, and creating dashboards.

![Elastic Beats Family](../assets/the-beats-family.png)

![How ELK Components Work Together](../assets/ELK-components.png)

---

## 2. Kibana Discover Tab & Investigation Controls

The **Discover** tab is the primary workspace in Kibana where SOC analysts search raw/parsed logs, spot spikes, and narrow down events.

![Kibana Discover Tab](../assets/discover-tab.png)

### Key Discover Elements

- **Index Pattern:** Selects which Elasticsearch index/data view (e.g., `vpn_connections`) you are querying and defines field mappings.
- **Search Bar:** Accepts KQL queries to filter matching logs.
- **Add Filter:** Lets you build field-based filters interactively without typing full query syntax manually.
- **Time Filter:** Restricts logs to a chosen time range.
- **Timeline:** Plots event counts over time so analysts can click bars to inspect specific windows or spot unusual log spikes (such as a spike on January 11, 2022).
- **Fields Pane:** Lists parsed fields on the left; clicking a field shows top values and occurrence percentages, with `+` (include) and `-` (exclude) filter controls.
- **Logs & Custom Table View:** Displays individual log rows and lets you select specific fields to build and save a clean, low-noise table view.

![Kibana Add Filter](../assets/kibana-add-filter.gif)

![Kibana Time Filter](../assets/kibana-time-filter.png)

![Kibana Timeline Spike View](../assets/kibana-timeline.png)

![Kibana Create Table View](../assets/kibana-create-table.gif)

---

## 3. Kibana Query Language (KQL)

**KQL** is used in the Kibana search bar to filter ingested documents via **free text search** or **field-based search**.

![KQL Search Bar](../assets/KQL-tab.png)

### Free Text & Wildcard Search

Free text matches whole terms across documents regardless of field—for example, `"United States"` returns matching documents, whereas `United` alone may return zero hits if exact whole-word matching applies, while `United*` uses a wildcard to match prefixes/words starting with `United`.

![KQL Free Text Search - United States](../assets/kibana-result-for-the-search-united-states.png)

![KQL Free Text Search - United](../assets/kibana-result-for-the-search-united.png)

![KQL Wildcard Search - United*](../assets/kibana-result-for-the-search-united-star.png)

### Boolean Operators (`AND`, `OR`, `NOT`) & Field Search

- **Field-Based Syntax (`Field : Value`):** Targets exact fields, such as `Source_ip : 238.163.231.224 AND UserName : Suleman`.
- **`AND`:** Requires both conditions to match (e.g., `"United States" AND "Virginia"`).
- **`OR`:** Matches logs containing either condition (e.g., `"United States" OR "England"`).
- **`NOT`:** Excludes matching terms/conditions (e.g., `"United States" AND NOT ("Florida")`).

![KQL AND Operator](../assets/kibana-results-for-United-States-AND-Virginia.png)

![KQL OR Operator](../assets/kibana-results-for-United-States-OR-England.png)

![KQL NOT Operator](../assets/kibana-results-for-United-States-AND-NOT-Florida.png)

![KQL Field-Based Search](../assets/kibana-results-for-field-based-search.gif)

---

## 4. Visualizations & Custom Dashboards

Analysts turn investigation queries and field relationships into charts and tables—and save them to the library to assemble reusable dashboards.

### Building & Saving Visualizations

- **Workflow:** Start from a field/Discover view or Visualization tab, choose a chart or table format, correlate fields (such as pairing `Source_IP` with `Source_Country`), and click **Save** (top right) to add a title, description, and library entry.
- **Example Triage Table (Failed VPN Logins):** On the `vpn_connections` data view across January 2022, filter for `action: failed` and display `UserName` and `Source_ip` columns to spot repeated failed authentication attempts or suspicious source IPs.

![Kibana Visualization Overview](../assets/Visualization-tab-overview.gif)

![Kibana Correlation Pie Chart](../assets/Correlation-option-Pie-chart.png)

![Kibana Correlation Table](../assets/Correlation-option-table.png)

![Kibana Save Visualization](../assets/Correlation-option-save.png)

![Failed VPN Connection Attempts Table](../assets/Failed-Connection-Attempts-Visualization.gif)

### Assembling Dashboards

Open **Dashboard → Create dashboard → Add from Library**, select saved visualizations and searches, resize/arrange/remove panels as needed, and save the dashboard.

![Kibana Custom Dashboard Overview](../assets/dashboard-use-overview.gif)
