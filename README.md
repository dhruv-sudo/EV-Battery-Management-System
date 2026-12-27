# EV-Battery-Management-System
The AI-Based Electric Vehicle Battery Management System (AI-BMS) is a full-stack intelligent battery monitoring platform that simulates the functionality of a modern Electric Vehicle Battery Management System.The system continuously monitors battery cells, battery modules, battery pack health, temperature, voltage, State of Charge (SOC).

Project Link: https://serene-selkie-3d0d68.netlify.app/

<div align="center">⚡ VoltBOM | EV Battery Management System
Component Sourcing & Bill of Materials Optimization





56 electronic components   •   194 simulated quotes   •   4 distributors   •   3 production volumes

[!\[Download interactive demo\]\(https://img.shields.io/badge/Download-Interactive%20Demo-008575?style=for-the-badge)](./VoltBOM-Demo.html?raw=true)
[!\[Excel model\]\(https://img.shields.io/badge/Excel-Cost%20Model-176A43?style=for-the-badge)](./VoltBOM.xlsx?raw=true)
[!\[Source code\]\(https://img.shields.io/badge/Source-Sourcing%20Engine-102338?style=for-the-badge&logo=github)](./engine.js)
</div>
📌 Project overview
Would paying ₹38,727 more for faster components let production start sooner?

For this 100-board order, the answer is no. Choosing the fastest quote for each part cuts average lead time from 17.4 to 9.5 days. Two components still take 42 days to arrive.

I built VoltBOM to explore how electronics buyers can make that decision before placing an order. The dashboard compares supplier prices, minimum order quantities (MOQs), quantity discounts and delivery estimates for an electric vehicle battery management system (BMS). An Excel model lets you trace the same lowest-cost decisions back to individual quotes.
[!NOTE]
This is a procurement simulation. I calibrated the sample prices to illustrate roughly 12% potential savings at 100 boards. The model calculates savings from the individual offers. Distributor names are illustrative, and the results do not represent live quotes or realized savings.

🚀 Try the interactive demo
Download [VoltBOM-Demo.html](./VoltBOM-Demo.html?raw=true) and open the saved file in a modern browser. The dashboard runs offline. The manufacturer links require an internet connection.
Change one quote and watch the order update
1. Choose 100 boards and open Suppliers.
2. Search for IRFB4110PBF, a power MOSFET used four times per board.
3. Edit the RS quote for 100–999 pieces. Change ₹83.91 to ₹99 and save.
4. Open Cost model. DigiKey now wins the line at ₹93.77 per piece. The order increases by ₹3,944 to ₹4,14,661.
5. Select Restore sample defaults before exploring the other scenarios.
🖥️ Dashboard previews
These figures summarize the dashboard’s default sample data for a 100-board build.
🔌 Supplier comparison
The build needs 400 MOSFETs. Choosing RS over the baseline offer saves ₹10,932. The parts arrive nine days later, but still three weeks before the last required components.

📊 Savings by component
Five parts account for ₹28,328 of ₹55,846 in modeled savings. I would confirm availability and prices for these five parts first, starting with the MOSFET and control microcontroller.

⏱️ Cost versus delivery

The CAN transceiver TCAN1042H and Schmitt-trigger inverter SN74LVC1G14 each have one quote in the dataset. Both take 42 days. To bring the build forward, I would request earlier delivery or a qualified second source for those two parts before paying to expedite others.

This estimate assumes all orders are placed together, suppliers meet their quoted dates and there is no opening inventory.
📈 Production volume analysis
Boards	Baseline order	Lowest-cost order	Cost per board	Potential savings	Reduction
1	₹13,531.32	₹8,968.63	₹8,968.63	₹4,562.69	33.72%
100	₹4,66,563	₹4,10,717	₹4,107.17	₹55,846	11.97%
1,000	₹37,35,290	₹32,12,930	₹3,212.93	₹5,22,360	13.98%
The prototype order includes 31 excess pieces to meet supplier minimums. Neither larger order requires excess purchases under the lowest-cost policy. The model assigns the full purchase cost to the current build.
🧰 Features
Workspace	What you can do
Overview	Compare spending by category, switch between per-board and order totals, and inspect the largest savings opportunities.
Components	Search the BOM by part number or manufacturer. Filter by category or single-source status.
Suppliers	Compare DigiKey, Mouser, element14 and RS. Edit minimum orders, delivery estimates and three price tiers.
Alternatives	Review 19 candidate parts for 10 single-source components. Open manufacturer specifications and identify engineering checks.
Cost model	Compare lowest-cost and fastest-delivery policies across prototype, pilot and production quantities.
Export	Download the sourcing plan, quotes, volume comparison or candidate list as CSV. Open the original sample in Excel.
🔍 Engineering review
A single-source flag means only one distributor quoted the part in this dataset. It does not establish market-wide scarcity.

For example, the BQ76952 supports up to 16 series cells, while the BQ76942 supports up to 10. The latter cannot monitor the same 16-cell configuration on its own. This is why all 19 candidates stay outside the cost calculation until engineering qualification.

The BOM illustrates purchasing decisions. It is not a validated EV circuit design.
🏗️ System architecture
```mermaid
flowchart TD
    A["Sample BOM and quotes"] --> C["Sourcing engine"]
    B["Browser edits and build volume"] --> C
    C --> D["Lowest order cost"]
    C --> E["Fastest delivery"]
    D --> F["Selected parts and order totals"]
    E --> F
    F --> G["Dashboard and comparisons"]
    F --> H["CSV exports"]
    A -. "Same initial data" .-> I["Independent Excel model"]
    I --> J["Order checks and supplier PivotTable"]
```
The browser handles calculations and stores quote edits locally. On a hosted copy, shared links preserve the selected view, volume and strategy. They exclude local quote edits. The Excel workbook operates independently.
🔄 Sourcing workflow
```mermaid
flowchart TD
    A["Calculate demand for one part"] --> B{"Is demand below the MOQ?"}
    B -->|Yes| C["Buy the minimum quantity"]
    B -->|No| D["Buy the required quantity"]
    C --> E["Apply the matching price tier"]
    D --> E
    E --> F{"Which policy is active?"}
    F -->|Cost| G["Select the lowest line total"]
    F -->|Delivery| H["Select the shortest lead, then lowest cost"]
    G --> I["Compare with the baseline quote"]
    H --> I
    I --> J["Sum all 56 lines and check the last arrival"]
```
📐 Cost model and decision logic
1. Required and purchased quantities
For part $i$ and distributor $j$, let $V$ be the number of boards and $q_i$ the pieces required per board.
\[
D_i = V q_i \qquad Q_{ij} = \max(D_i,\mathrm{MOQ}_{ij})
\]
The model buys the minimum quantity needed to meet both demand and the supplier minimum. It does not deliberately buy extra pieces to reach the next price break.
2. Volume pricing
The purchased quantity determines the unit price for the entire line. The JavaScript engine rounds the unit price to integer paise before multiplication.
const need = item.qty * volume;
const buy = Math.max(q.moq, need);
const tier = buy >= 1000 ? 2 : buy >= 100 ? 1 : 0;
const price = q.prices[tier];
const total = buy * Math.round(price * 100);
For the MOSFET example, 400 pieces qualify for the middle tier. At ₹83.91 each, the RS quote totals ₹33,564.
3. Supplier selection
- Baseline uses the first listed quote for each part as a consistent comparison point.
- Lowest cost selects the smallest purchase total for each line.
- Fastest delivery selects the shortest quoted lead time and breaks ties using the lower purchase total.
- Exact ties retain the first offer in the dataset.
4. Order cost and savings
Let $B$ be the total baseline spend and $C$ the selected order cost.
\[
\text{Cost per board}=\frac{C}{V}
\qquad
\text{Savings rate}=\frac{B-C}{B}\times100\%
\]
At 100 boards, the difference between ₹4,66,563 and ₹4,10,717 is ₹55,846. Dividing by the baseline gives 11.97%.
5. Material availability
\[
T_{\text{ready}}=\max_i L_i
\qquad
T_{\text{average}}=\frac{1}{N}\sum_{i=1}^{N}L_i
\]
Each of the $N$ component lines has one selected lead time $L_i$. The average describes a typical line. The maximum determines when all materials are available under the stated assumptions.

Freight, taxes, assembly, inventory credits, stock constraints and discounts spanning multiple parts are outside this model.
🛠️ Technology stack
Layer	Technology	Role
Interface	HTML5, CSS, SVG	Responsive dashboard, charts and tables
Calculation	JavaScript	Quantity breaks, supplier selection and scenario analysis
Data	JavaScript objects, browser local storage	Sample offers and browser-specific overrides
Reporting	Excel, XLOOKUP, PivotTable, CSV	Traceable order calculations and distributor spend
Verification	Node.js, built-in assertions	Automated checks of prices, quantities and purchasing decisions
📂 Project structure
File	Purpose
[index.html](./index.html) · [styles.css](./styles.css)	Application shell and responsive layout
[app.js](./app.js)	Navigation, editing, comparisons, sharing and exports
[data.js](./data.js)	Component records, quoted terms and candidate links
[engine.js](./engine.js)	Supplier selection and costing logic
[test.cjs](./test.cjs)	Reproducible test cases
[VoltBOM.xlsx](./VoltBOM.xlsx)	Editable Excel workbook
[VoltBOM-Demo.html](./VoltBOM-Demo.html)	Standalone offline dashboard
docs/previews · [lead-time.svg](./lead-time.svg)	Visual summaries used in this README
🚀 Installation and testing
Run the dashboard
Download the repository ZIP, extract it and open index.html. No package installation, account, database or API credentials are required.

For local development, start a server from the extracted folder with Python 3.
python -m http.server 8000
Open localhost:8000.
Run the automated tests
With Node.js 18 or newer, run the following command from the repository root.
node test.cjs
The tests check the dataset counts, both purchasing policies, all three build volumes, price breaks, minimum orders, the 42-day lead time and the MOSFET price-change example.
Audit the Excel model
1. Open [VoltBOM.xlsx](./VoltBOM.xlsx?raw=true) in Excel 2021 or Microsoft 365.
2. Change component quantities in BOM or supplier terms in Quotes.
3. Follow the XLOOKUP calculations in Orders and review the totals in Summary.
4. Use Data → Refresh All to update the distributor PivotTable.
🎯 Future scope
- Import dated supplier quotes and available stock with source references.
- Include freight and supplier-level discounts when comparing orders.
- Model inventory carryover from prototype builds to production.
- Track engineering approvals, package compatibility and qualification evidence for substitutes.
<div align="center">👨‍💻 Author
Dhruv Choudhary

B.Tech in Electronics and Communication Engineering
Delhi Technological University · Class of 2027

Electronics • Component Sourcing • Supply Chain Analytics

⭐ If VoltBOM helped you compare sourcing decisions, consider starring the repository.
</div>
