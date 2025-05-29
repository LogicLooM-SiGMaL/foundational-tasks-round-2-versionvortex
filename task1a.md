# Please write your answers for Task 1A here ...

**Activity 1**

whoami

**Output:**
Bhupendra Kumar Sahu

**Activity 2**

pwd


**Output:**
/home/bhupendra

**Activity 3** 

mkdir task1
cd task1
wget -O myfirsttask.xlsx https://docs.google.com/spreadsheets/d/1jS67n5TZV6WLcTHyPWreRLQ-kSRojIzh/edit


**Activity 4**

xlsx2csv -s 1 myfirsttask.xlsx scores.csv
cut -d',' -f2- scores.csv > cleaned.csv


**Activity 5**

grep -i "Tamil Nadu" cleaned.csv | wc -l


**Output:**
24









