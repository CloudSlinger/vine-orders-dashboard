# Vine Orders Dashboard

A browser-based dashboard for Amazon Vine itemized reports. Track orders, shipments, cancellations, and estimated tax value (ETV) across one or more reports.

## Getting Started

1. Download `index.html` and open it in your browser. No installation or build step is required.
2. Select or drag in one or more Vine itemized reports. The dashboard accepts `.xlsx`, `.xls`, `.csv`, and `.pdf` files. PDF reports must be the text based itemized report downloaded from Amazon, not a scan or photo.
3. Use the filters to explore your orders. In **All Orders**, select **Export CSV** to save the rows currently shown.

## Features

### Orders and Trends

- Combine multiple reports and years, and merge overlapping order entries.
- Review order trends by month, week, weekday, and value tier, plus rolling 30, 60, 90, and 180 day totals.
- Find your highest-value days and see predicted best days and product categories.
- Review shipping times and cancelled orders.
- Add unshipped and forecast items yourself under **Unshipped & Forecast Items**, then choose whether to include them in the trackers and tax figures.

### Automatic Forecast Cleanup

- Automatically remove forecast items when the ASIN and order date match a single non-cancelled order in an imported report.
- Matching items are excluded from forecast calculations even if you keep them visible, so trackers and estimates count each order only once.
- Select **Undo** to restore automatically removed items.

### Saved Vine Searches

- Save, edit, and reorder frequently used Vine search keywords.
- Select a keyword to open the search in Amazon Vine in a new tab.

### Limit Trackers

- **Taxable Value Limit Tracker:** set a rolling estimated tax value limit and window, get a warning at a percentage of your limit, see when you go over it and when you will be back under, and switch between **All Items** and **Shipped Items Only**. Cancelled orders are netted against the total.
- **Order Quantity Limit Tracker:** set a maximum number of orders over a rolling window of days, with a warning point. It shows when you fall back under the limit if you place no new orders.
- View quarterly estimated tax payments for planning. Enter your own **Taxable Percentage**. The chart marks every due date, with April 15 highlighted.
- Mark a quarter **Paid** and edit its **Amount Paid** to match what you actually paid. The CPA Tax Report shows the same amounts, and you can edit them there too.

### Annual Taxable Value Budget

- Set an annual taxable value budget and choose when to receive a warning.
- See how much of your budget remains, how much you can average per day, and your projected year-end taxable value.
- Receive alerts as you approach, reach, or exceed your budget.

### Review Ratio Tracker

- Set the **Ratio Amazon Requires**, the **Orders Amazon Requires**, and your **Evaluation Period Start**. By default the period starts 179 days before the as-of date.
- **Your Vine Tier** (Silver or Gold) sets the daily limit for you and decides which alert you see: Silver members are told they cannot qualify for Gold, Gold members are told they cannot keep Gold. **Items You Can Pick per Day** (3 for Silver, 8 for Gold, editable) is used with your Evaluation Period Start to check the minimum orders. If you are short of the minimum and the days left times your daily limit cannot cover what you still need, the Minimum Orders tile and note say so and the bell shows a **Not Enough Days Left** alert. It does not account for shipping or review time.
- Counts only shipped items from your loaded reports. Future and forecast items are not included.
- **Total Reviews** is the number of items you have checked as reviewed in **Items You Have Reviewed**. It cannot be typed in.
- Tiles show your orders, total reviews, review ratio, total reviews needed, minimum orders, and how many more orders can go unreviewed. The ratio shows as a whole percentage, or with one decimal when it is not whole, and never rounds up past your requirement.
- **Evaluation Period Progress** shows how far through the period you are, with days left counted through midnight Pacific.
- **Review Runway** projects your review count and the reviews you need, based on your average orders per week over the last four full weeks.

### Items You Have Reviewed

- Check off the products you have reviewed. Your selection is saved in your browser and stays when you load new reports, because items are matched by ASIN.
- Filter with **All Items**, **Reviewed**, **Not Reviewed**, **Overdue**, and **Reminders Due**. The dashboard remembers your last tab.
- Search by product name, ASIN, or Amazon link. Paste a list of ASINs or Amazon links and select them all at once.
- Sort any column, select or deselect everything shown, and use **Mark Done** on a single row.
- See **Days Since Order** and **Days Since Shipped**. Set an **Overdue After** number of days to highlight items that have waited too long.
- **Write Review** opens the item's Amazon review page. Product names link to the product page.
- Use **+ Set Reminder** to choose a date. When the reminder is due, look for it under **Reminders Due** or in the **Alert Bell**.

### Review Helper

- Each item has a **Review Helper** button. Type your own notes about the product, choose a length and tone, and select **Copy AI Prompt**.
- Paste the prompt into any AI chatbot. It asks for a title and a review written only from your notes, with a check list of anything it was unsure about.
- Notes autosave as you type and are marked as saved when you select **Save Notes**. The button shows a blue outline when an item has notes.
- The dashboard does not contact any AI service and does not write reviews for you. You read the result, correct anything that is not true, and post it on Amazon yourself. Reviews should reflect your own experience with the product.

### Gift, Donate or Sell Eligibility

- Counts six months from each order date, as the Amazon Vine Voices Participation Agreement requires before you sell or give possession of an item.
- Shows items that are eligible now, in the next 30 days, or not yet eligible, with the date each becomes eligible, its value, and a search box.
- Check the box on an item, or click **Ignore**, to hide it from the lists. Use the header checkbox or **Ignore Shown** for everything in the tab. Ignored items move to an **Ignored** tab where you can restore them with **Undo Ignore** or **Restore Shown**. Your choices are saved in your browser and included in Download Backup.
- Check Amazon's current terms before you act. This is a planning aid and not tax or legal advice.

### CPA Tax Report

- Pick a year to review orders by order date across all loaded reports, whatever the page filters are set to. Forecast items are left out.
- Optionally enter your Form 1099 Box 1 amount to compare it with your net estimated tax value, see the federal payments you recorded in the tracker, and leave notes for your tax preparer.
- Download a **Summary PDF**, a **Detailed PDF**, or a **ZIP** package with both PDFs, a separate 1099 comparison, Excel records, fillable expense and item disposition templates, and your notes.
- Everything is built in your browser and works offline. Box 1 and notes stay in the open tab and are not saved. Payment amounts are saved in your browser with the tracker. It is for review only and is not tax advice.

### Report Update Reminders

- Only the current calendar year's report triggers update reminders. You can load older reports for comparison without getting reminders to replace them. If you load only past years, no report update reminder appears.
- After **4 days**, the dashboard suggests checking for a newer report. After **7 days**, it warns that the report may be outdated. The clock starts when you first import that data. Renaming or reimporting an unchanged report does not reset it.
- Reminders appear below the loaded reports and in the **Alert Bell**. Choose **Open Vine account** to download your latest itemized report, then **Import report** to load it. You can also choose **Remind me tomorrow** or **Dismiss**.
- To turn these reminders on or off, open **Alert Settings** and look for **Report update reminders (current year only)**.

### New Cancellation Detection

- The dashboard remembers which cancellations it has already seen, by order number and ASIN only, never the full report. Your first load sets the baseline, so nothing is flagged then.
- When you import another report and it contains cancellations you have not seen, the Cancelled Orders card shows how many are new, their total cancelled value, and a **View New** list. New rows are tagged in the table. **Mark All as Seen** clears them.
- The bell shows the same alert, and **Dismiss** on it marks the cancellations as seen. Adding an older report can flag its cancellations as new; use Mark All as Seen if they are not.

### Alert Bell

- A bell at the top right of the dashboard shows a badge with the number of alerts that need attention. Click it to see them, and click an alert's title to jump to its report.
- Alerts: **Report Update Reminders**, **New Cancellations** (cancelled orders that were not in your earlier imports), **Silver: Gold Upgrade Runway** and **Gold: Keep Gold Runway** (not enough days left to reach the orders Amazon requires; only the one for your tier appears), **Review Reminders** that have arrived for items you have not reviewed, **Duplicate ASINs in Forecast**, **Limit Warnings** (Taxable Value and Order Quantity are separate alerts, each at or past your warning level), **Quarterly Estimated Tax** payments that are overdue or due within 14 days, and **Gift, Donate or Sell** items that have passed six months.
- Choose **Dismiss All** to clear the alerts currently shown. Select **Undo** to restore them.
- Each alert can be **dismissed** (it returns if the items change), **snoozed** for a day, or **turned off** for good. **Show Hidden** brings dismissed and snoozed alerts back.
- **Customize** has a bell on each report that has an alert. Click it to turn that report's alerts on or off. Hiding a report also stops its alerts. A separate Alert Bell switch turns the whole bell off.
- Alerts only update while the dashboard is open. Your choices are saved in your browser and included in Download Backup.

### Side Navigation

- A panel lists every report you have turned on, in your order, with its icon. Click one to jump straight to it. The report you are viewing is highlighted as you scroll.
- Type in the **Search Reports** box to filter the list. It shows how many reports match, Enter jumps to the first one, and Escape clears the search.
- **Customize** is pinned at the bottom of the panel.
- The panel icon next to **Customize** minimizes the panel to a slim icon-only strip (hover an icon to see the report name; the magnifier opens search). Click it again to expand. Use the **×** at the top to hide the panel completely.
- Reopen a hidden panel from the small tab on the edge of the screen. Use the arrows icon to move it to the other side.
- On narrow screens the panel slides over the page instead of pushing it aside.
- Whether it is open, minimized, and which side it is on are remembered in your browser and included in Download Backup.

### Layout and Data

- Drag report cards and summary tiles to rearrange them, or use **Customize** to reorder and hide sections. The dashboard saves your layout in your browser. Select **Reset Layout** to restore the default order.
- Use **Download Backup** to save your settings, limits, reviewed selections, reminders, and notes. Report data is not included.
- Switch between light and dark themes.

## Privacy

The dashboard processes imported reports in your browser and never uploads them. Your settings, reviewed selections, reminders, and review notes are stored in your browser only. Keep personal spreadsheets, CSV exports, and any generated `vine_data.js` file out of the repository.

## Disclaimer

All figures, including estimated tax values, taxable percentages, limit tracking, and quarterly payment amounts, are calculated from the report data you load and are for estimation purposes only. Nothing here constitutes tax, legal, accounting, or financial advice, and no guarantee is made about accuracy or completeness. Tax rules, rates, and due dates can change and may not reflect your situation, such as state or local taxes. Confirm amounts and deadlines with the IRS or a qualified tax professional before filing or paying.

This project is provided "as is," without warranty of any kind. To the fullest extent permitted by law, the authors are not liable for any damages, penalties, interest, or losses arising from its use.

## Trademarks

Amazon, Amazon Vine, and related names are trademarks of Amazon.com, Inc. or its affiliates and are used only to describe the report format this tool reads. This project is not affiliated with or endorsed by Amazon.

## Third-Party Software

Includes [SheetJS Community Edition](https://sheetjs.com/) (Apache License 2.0) to read spreadsheet files and [PDF.js](https://mozilla.github.io/pdf.js/) by Mozilla (Apache License 2.0) to read PDF files. Their copyright notices are kept at the top of the bundled libraries in `index.html`.

## License

Free for personal and other non-commercial use, under the [PolyForm Noncommercial License 1.0.0](https://polyformproject.org/licenses/noncommercial/1.0.0). You may use, share, and copy it, but you may not sell it, resell it, or include it in a paid product or service. See the `LICENSE` file for the full terms.
