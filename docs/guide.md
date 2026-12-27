---
# Introduction
---
This document provides instructions for using **ExcelQDA**, an Excel-based tool designed to assist with qualitative data analysis. Below, you'll find guidance on enabling macros, using shortcuts, managing your data, building a code book, utilizing the auto-coding feature, and generating reports.

## Table of Contents
* [Macros](#enabling-macros)
* [Shortcuts](#shortcuts)
* [Data](#data)
* [Code Book](#code-book)
* [Auto Code](#auto-code)
* [Report](#report)

---
# Macros
---
* Always enable macros when opening the tool. When you open the spreadsheet, look for the **Security Warning** near the top of the screen.
* Click on **Enable Content** to proceed.

---
# Shortcuts
---
* The **Shortcuts** sheet contains useful keyboard shortcuts for navigating the spreadsheet. You can also access these from the Excel **Macros** menu by clicking on **View** and then **Macros**.

Here is the list of shortcuts:

* **Ctrl-L**: **ClearDataSheet** - This macro clears ALL comments from the data sheet. It should only be used to start a new project to remove any existing notes.
* **Ctrl-A**: **AutoCode** - This auto-codes the entire column on the **Data** sheet. It uses codes specified in the **AutoCode** sheet by searching for phrases in **AutoCode sheet column B** and applying the corresponding code from **column A**.
* **Ctrl-Q**: **QuickCode** - Allows you to quickly code the active cell by typing in a code number.
* **Ctrl-F**: **OutputTable** - Run this after you've finished coding to set up the **Report** sheet and generate analytical data.
* **Ctrl-K**: **ClearCurrentColumn** - Clears all comments from the active column on the data sheet.

---
# Data
---
* To begin using the tool, go to the **Data** sheet and paste in the data you wish to analyze. **Column A** must always contain a unique identifier, such as a response ID. If your data lacks such an identifier, simply use a sequential numbering (e.g., 1, 2, 3...) in **Column A** until the end of your data.
* Once your data is pasted, you'll need to build the codebook. If you haven't done so yet, refer to the **Code Book** section of this guide.
* To start coding, either press Ctrl-L, or navigate to the Excel **View** menu, then click **Macros**. From the Macros menu, select the **ClearDataSheet** macro. This will remove all existing comments from the data sheet, providing a clean slate for coding.
* To add a code manually, click on the cell you want to code and press **Ctrl-Q**. A popup will appear. Type the number of the code you wish to add (found in **Column A** of the **Code Book** spreadsheet). For best results, use use two screens with a copy of the **Code Book** open on your second screen.
* For automatic coding, utilize the **Auto-Coder** feature. Refer to the **Auto Code** section for detailed instructions on its use.
* If you need to delete an incorrect code, right-click on the cell and select **Delete Note**.
* To clear all notes from an entire column (rather than just a single cell), you can either press **Ctrl-K** or, from the Excel **View** menu, click **Macros**, **View Macros**, and then select **ClearCurrentColumn**. This is particularly useful if you encounter issues with the auto-coder after it has processed an entire column.
* Once your data coding is complete, proceed to the **Report** section of this guide.

---
# Code Book
---
* To build your code book, start by entering at least a category in **Column C**. If you would like to use hierarchical classification, enter any subcategories starting at **Column D** and ending at **Column G**.
* In **Column G** and **Column H**, specify any special rules for when to use or not use a particular code. This ensures consistency if multiple people are coding the same data. These columns are optional.
* In **Column J**, provide examples of the code's application. Similar to the special rules specified in the previous step, this aids consistency and is optional.
* Optionally, you can colour code your categories by setting the fill colour on a row to the colour of your choice. This would cause
any code added in future to the **Data** sheet to be filled with the same colour. The purpose of doing this would be to allow filtering on the **Data** sheet for codes based on fill colour.
* Every time you create a new code, ensure that the formulas in **Column A** and **Column B** are extended down to the last row of your data. By default, the formula is dragged down to row 51, so you'll only need to adjust it if you create more than 500 codes.

---
# Auto Code
---
* To use the AutoCode feature, go to the **AutoCode** sheet and enter a phrase in **Column G**.
* In **Column B** to **Column F**, you can enter the category combination you want to automatically apply when the corresponding phrase is found. For example, if you enter “Can not download the app” in **Column G** and "DH_ERROR" in **Column B**, the auto-coder will automatically apply the "DH_ERROR" category whenever that phrase appears.
* It's crucial that the codes you use for auto-coding are present in the **Code Book** sheet. If you run the auto-code with codes not found in the Code Book, you will get an error message noting that the code does not exist.
* To run the auto-coder, first select the **Data** sheet. Then, select the column you wish to auto-code. Once selected, you can either press **Ctrl-A** or, from the Excel **View** menu, click **Macros** and then select **AutoCode**.

---
# Report
---
* To generate a report after your data has been coded, press **Ctrl-F**. This process may take some time based on the amount of coded data.
* Once the report is generated, you can use the **Report** sheet for analysis of your coded data.