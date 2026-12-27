# EV-Battery-Management-System
The AI-Based Electric Vehicle Battery Management System (AI-BMS) is a full-stack intelligent battery monitoring platform that simulates the functionality of a modern Electric Vehicle Battery Management System.The system continuously monitors battery cells, battery modules, battery pack health, temperature, voltage, State of Charge (SOC).

Project Link: https://serene-selkie-3d0d68.netlify.app/

VoltBOM | EV Battery Management System
Component sourcing, supplier comparison and bill of materials (BOM) optimization

Would you pay ₹38,727 more to get components faster if the last two parts still arrived on day 42?

I built VoltBOM to answer that question for a 100-board EV battery management system (BMS) order. The dashboard compares 194 simulated quotes for 56 electronic components across four distributors. An Excel workbook lets you audit each purchase decision.

[Explore the Excel model](./VoltBOM.xlsx) · [Inspect the sourcing logic](./engine.js) · [Review the sample quotes](./data.js) · Run locally
Simulation scope
I calibrated the sample prices to illustrate roughly 12% potential savings at 100 boards. The calculation uses individual quotes. All prices, lead times and minimum orders are illustrative. The results represent a purchasing scenario, not realized savings or live offers.

What would I buy?
For 100 boards, I would choose the ₹4,10,717 lowest-cost plan and prioritize supplier outreach for two parts. Both the CAN transceiver (TCAN1042H) and the Schmitt-trigger inverter (SN74LVC1G14) have just one quote each, with a 42-day lead time.
Purchasing policy	Order cost	Average lead time per part	Last part arrives
Lowest order cost per part	₹4,10,717	17.4 days	Day 42
Fastest delivery per part	₹4,49,444	9.5 days	Day 42
The faster plan cuts average lead time by 7.9 days. It leaves the earliest date when all materials are available unchanged. This comparison assumes simultaneous orders, accurate lead times and no existing stock.
Where the savings come from
Five of the 56 parts account for ₹28,328 of ₹55,846 in potential savings at 100 boards. I would validate these five quotes first.
Component	Part number	Modeled savings
Power MOSFET	IRFB4110PBF	₹10,932
Control microcontroller	STM32G431CBT6	₹7,783
Switching MOSFET	BSC010N04LS	₹4,868
Dual gate driver	UCC27524A	₹2,385
NTC thermistor	NTCLE100E3103JB0	₹2,360
One decision in detail
Each board uses four IRFB4110PBF MOSFETs. At 100 boards, all four quotes meet the required quantity of 400 pieces without excess purchases.
Distributor	Price per piece	Minimum order	Line total	Lead time
element14 · baseline	₹111.24	1	₹44,496	12 days
RS · lowest cost	₹83.91	5	₹33,564	21 days
DigiKey	₹93.77	1	₹37,508	28 days
Mouser	₹103.01	1	₹41,204	42 days
Choosing RS saves ₹10,932. Its nine extra days fit within the existing 42-day wait for other parts.

Try changing the decision. Select 100 boards, search Suppliers for IRFB4110PBF, and edit the RS price for 100–999 pieces from ₹83.91 to ₹99. DigiKey becomes the lowest-cost supplier. The order increases by ₹3,944 to ₹4,14,661. Choose Restore sample defaults to reset local edits.
How volume changes the decision
Boards	Baseline spend	Lowest spend	Cost per board	Potential savings
1	₹13,531.32	₹8,968.63	₹8,968.63	33.72%
100	₹4,66,563	₹4,10,717	₹4,107.17	11.97%
1,000	₹37,35,290	₹32,12,930	₹3,212.93	13.98%
The prototype order buys 31 excess pieces to satisfy minimum order quantities (MOQs). The two larger builds have no excess pieces under the lowest-cost policy. Each scenario charges the full purchase to that build.
How the model works
1. Multiply the board count by the number of pieces per board.
2. For every supplier, buy the greater of required pieces and MOQ.
3. Apply the price for the purchased quantity to the whole line. Price breaks occur at 100 and 1,000 pieces.
4. Compare the first listed quote for each part with the selected quote. Lowest cost minimizes line spend. Fastest delivery minimizes lead time and uses price to break ties. Exact ties retain the first offer.
5. Sum the selected lines. Divide the difference from baseline by baseline spend to calculate the savings percentage.
The JavaScript engine calculates in integer paise. Each line is independent. Freight, taxes, shared supplier discounts, assembly and inventory credits are excluded. The first listed quote is a comparison convention, not an actual purchasing history.
Engineering review
Ten parts have a single quoted distributor in the sample. The Alternatives view links 19 candidates to manufacturer specifications and highlights checks such as cell count, current rating, pinout and operating range.

For example, the BQ76952 supports up to 16 series cells. The BQ76942 supports up to 10, so it cannot cover the same 16-cell configuration on its own. All candidates remain outside the cost calculation until qualified. This illustrative BOM is not a validated vehicle design.
Run locally
Open index.html in a modern browser, or run the following command from the repository root.
python -m http.server 8000
Open localhost:8000. No build step, API keys or database are required.
- Overview shows category spend, volume comparisons and the five largest savings opportunities.
- Components filters the BOM by manufacturer, part number or category.
- Suppliers compares quotes and allows local edits to prices, MOQs and delivery estimates.
- Alternatives lists single-source risks and candidate screening notes.
- Cost model switches between cost and delivery priorities across all three production volumes.
Use Export to save the current sourcing plan, quotes, alternatives or volume comparison as CSV. Shared links preserve the page, production volume and strategy. Quote edits stay in the browser.
Audit the workbook
Open [VoltBOM.xlsx](./VoltBOM.xlsx) in Microsoft 365 or Excel 2021. Edit quantities in BOM and supplier terms in Quotes. Trace the XLOOKUP formulas in Orders, then use Data → Refresh All to refresh the distributor PivotTable. The workbook starts from the original sample and operates independently of browser edits.
Verify the results
Run the tests with Node.js 18 or newer.
node test.cjs
The tests check part and quote counts, all three order volumes, both sourcing policies, MOQ handling, tier boundaries, the 42-day bottleneck and the MOSFET price-change example.
Dhruv Choudhary
B.Tech, Electronics and Communication Engineering · Delhi Technological University · Class of 2027
