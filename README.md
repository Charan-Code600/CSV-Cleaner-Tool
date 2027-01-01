





<!-- ==================== ANIMATED BANNER ==================== -->


<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=cylinder&color=0:0f2027,100:2c5364&height=160&section=header&text=CSV%20Cleaner%20Tool&fontSize=44&fontColor=FFB800&animation=scaleIn&fontAlignY=42&desc=Python%20%7C%20Pandas%20%7C%20Data%20Cleaning&descSize=18&descAlignY=68" width="100%"/>
</div>


<!-- ==================== Tagline ==================== -->

<div align="center">

### A command-line tool that inspects a messy CSV file, counts the missing values, removes duplicate rows and cleans the data in three different ways, saving the result as a new file.

</div>

<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>



<!-- ==================== Open to Freelance Work ==================== -->

<p align="center">
    <img src="https://img.shields.io/badge/Status-Open%20to%20Freelance%20Work-brightgreen?style=for-the-badge&labelColor=1a1a2e" />
</p>



<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>



<!-- ==================== Badges ==================== -->

<div align="center">

# $\textsf{\color{#FFB800}{Badges}}$



</div>

<div align="center">

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Dependencies](https://img.shields.io/badge/Dependencies-pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Interface](https://img.shields.io/badge/Interface-CLI-2B2B2B?style=for-the-badge&logo=gnubash&logoColor=white)
![Status](https://img.shields.io/badge/Status-Complete-FFB800?style=for-the-badge)

</div>


<!-- ==================== GLOWING DIVIDER ==================== -->

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12&height=4&width=1200" width="100%" />
</p>































## Features

- 📂 Load any CSV file by name (type `close` anytime at the file prompt to exit)
- 🔍 Check missing values — see exactly how many are missing per column
- 🔁 Remove duplicate rows, with an option to save the cleaned file
- 🧹 Clean the data three ways:
  - Fill missing values with `0`
  - Delete rows that have any missing values
  - Fill missing values with the column average (numeric columns only)
- 💾 Save cleaned data under a new filename — the original file is never overwritten unless you save with the same name
- ⚠️ Leaving the save filename blank simply skips saving, instead of crashing
- ❌ Handles missing files, invalid menu options, and read errors gracefully

## Requirements

- Python 3.x
- pandas (`pip install pandas`)

## How to Run

```bash
python csv_cleaner.py
```

## How to Use

1. Run the program.
2. Enter the name of the CSV file you want to clean (it must be in the same folder, or give the full path). Type `close` instead to exit without opening a file.
3. Once loaded, the file's contents are shown, and you can choose from the menu:
   - **1** — Check missing values per column
   - **2** — Remove duplicate rows (you'll be asked for a filename to save the result)
   - **3** — Clean the data (fill with 0s, drop rows, or fill with the average), then save
   - **4** — Close this file and return to the file prompt
4. If you leave the "Save file name" prompt blank, your changes stay in memory for that session but aren't written to disk.
5. Type `close` at the file prompt anytime to exit the program.

## Technologies Used

- Python
- Pandas

## Author

**Charan Aade | Python Developer**

🔗 [GitHub](https://github.com/Charan-Code600)



