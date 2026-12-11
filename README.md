# DS-607 Big Data Analytics — Semester Project (CCP)
## P10: Global Grain Stock-to-Use Ratios as a Food-Security Early Warning

- **Student Name:** Syed Yasir Shahbaz
- **Roll Number:** 2023-uam-4612
- **Course:** DS-607 Big Data Analytics 3(2-1), Fall 2026
- **Instructor:** Ms. Ramsha Ahmad
- **Institution:** Faculty of Computing, MNS University of Agriculture, Multan
- **Repository:** https://github.com/SyedYasirShahbaz1310/bda-ccp-p10-2023-uam-4612

### Reproduction Steps
1. Open `notebooks/01_p10_end_to_end_pipeline.ipynb` in **Google Colab**.
2. Mount Google Drive (`drive.mount('/content/drive')`).
3. Run the ingestion cell to download `psd_alldata_csv.zip` from USDA FAS PSD Online (`https://apps.fas.usda.gov/psdonline/downloads/psd_alldata_csv.zip`).
4. Execute all cells top-to-bottom under `SparkSession` (`master("local[*]")`).
