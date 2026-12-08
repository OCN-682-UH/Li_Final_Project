# Analyzing RGB Wildlife Cameras To Monitor Rice Plant Greenness 

OCN 682 / MBIO 612, Fall 2026: Final Project Report
By Timothy Li

**Published report:** [Finished Report](https://01a25780-03be-f851-b7c8-6aa5cc58ebaa.share.connect.posit.cloud)

**Background:** Hawaiʻi currently imports over 140 million pounds of rice annually (UH News, 2025) and the rising cost of local food production has made it increasingly more difficult to decrease our reliance on imported goods. There is, however, interest in reinvigorating local agricultural production due to ample suitable land and policy goals to enhance food security and self-sufficiency, but the question of ‘how?’ arises.

Rice was once a major crop in Hawaiʻi and consistent rainfall on the windward side of the Hawaiian Islands provided abundant moisture for this crop (Giambelluca et al., 2013). However, because rice has not been grown on the islands for decades, local farmers face many uncertainties including invasive species, pests and disease, and land preparation which would only increase impending costs. Local and small farmers need cost-effective, accessible tools to reduce costs and support viable crop production on the island.

Today, effective crop monitoring strategies could be utilized as a mechanism to combat the challenges of high labor costs, mainland competition, and shifting consumer preferences. RGB wildlife cameras are a cheap alternative to more advanced remote sensing technologies with the potential to become an effective monitoring tool. These cameras are cost-effective, user-friendly, and ideal for high resolution visual tasks (Pinkas et al., 2024).

**Objectives / Research Questions:** The overarching goal of this project is to contribute to developing profitable rice farming practices for small-scale farmers in Hawaiʻi. This research is aimed at assessing the utility of low-cost RGB wildlife cameras as a cost-effective tool to capture the intensity of green light reflected by rice plant leaves, or “greenness”, and monitor rice plant nutrient status. The research is designed to answer two specific questions: 

(i) Can low-cost RGB wildlife cameras accurately quantify rice greenness changes? 

(ii) Do greenness measurements computed from low-cost RGB camera images correlate well with leaf nitrogen status to optimize nitrogen fertilization and increase rice yields in Hawaiʻi?

**Repository Structure**
```text
/Li_Final_Project
├── /Data
│   ├── /Processed
│   │   ├── GCC_dataset.csv
│   ├── /VP01 Game Camera Images
│   │   ├── .DS_Store
│   └── .DS_Store
│   └── Image_Analysis_Example_Photo_1.png
│   └── Image_Analysis_Example_Photo_2.png
├── /Outputs
│   ├── /3-day 95th Percentile Time Series
│   │   ├── Hitomebore 3-day 95th Percentile Rectangle 3 Green.png
│   │   ├── Hitomebore 3-day 95th Percentile Rectangle 4 Black.png
│   │   ├── Koshihikari 3-day 95th Percentile Rectangle 1 Blue.png
│   │   ├── Koshihikari 3-day 95th Percentile Rectangle 2 Red.png
│   ├── /Full Time Series Plots
│   │   ├── Hitomebore Rectangle 3 Green.png
│   │   ├── Hitomebore Rectangle 4 Black.png
│   │   ├── Koshihikari Rectangle 1 Blue.png
│   │   ├── Koshihikari Rectangle 2 Red.png
│   └── .DS_Store
│   └── Final Independent Project Presentation.pdf
├── /Scripts
│   └── rsconnect/documents/Final Independent Project Script.qmd/connect.posit.cloud/timothyli1
│   └── Final Independent Project Script.html
│   └── Final Independent Project Script.qmd
└── README.md    
```
**Data Acquisition:**  The data was collected through December 2025 to April 2026 for my own research project. Access to these photos was granted by my advisor Dr. Tomoaki Miura. Due to the very large size of all the images, uploading them directly into github was not plausible. As an alternative, [here](https://drive.google.com/drive/folders/1cYFpsG0nbCzB6TmXzd9BROYQaUpNqo5x?usp=sharing) is a link to the google drive with all the images for the camera Voopeak 01. 

**Packages Needed**

```text
install.packages("tidyverse")
install.packages("magick")
install.packages("jpeg")
install.packages("grid")
install.packages("ggplot2")
install.packages("exifr")
install.packages("purrr")
install.packages("here")
```

**Order of Scripts/Functions:** The first step is downloading the images to your computer from the shared google drive folder. Once downloaded, the only script to run is `Final Independent Project Script.qmd`. The file path will likely need to be adjusted to where the images were downloaded. 

**Non-automated Steps:** The code will run as originally written with no manual changes to be made for the current outputs. However, adjustments can be made to test various regions of interest or the number of photos run through the function. In the `photo_analysis` function, the lists in the `rects` object can be adjusted to create different sizes of regions of interest. For the `indices`, It ultimately be deleted entirely to input every photo as long as it's deleted from the `map_dfr()` step as well. Adjusting the `by = ` argument will also change how many photos are input. 

