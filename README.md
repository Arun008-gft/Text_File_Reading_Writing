# Create README.md documentation

readme = """# Text File Reading and Writing Using Python

## Project Description
This project demonstrates text file handling using Python.
It reads a text file, counts lines and words, finds the
10 most common words, and generates a report.txt file.

## Technologies Used
- Python 3
- Google Colab
- Collections Counter
- Regular Expressions
- UTF-8 Encoding

## Concepts Learned
- read()
- readline()
- readlines()
- write()
- File handling using with
- UTF-8 encoding
- Word counting
- Exception handling

## Features
1. Reads text files.
2. Counts total lines.
3. Counts total words.
4. Finds the 10 most common words.
5. Generates report.txt.
6. Supports Tamil text using UTF-8.
7. Handles empty and missing files.

## How to Run
1. Open Google Colab.
2. Upload or open the notebook.
3. Run all the cells in order.
4. The program reads story.txt.
5. The analysis results are displayed.
6. The report is saved as report.txt.

## Sample Input

Apple is good.
Apple is tasty.
Python is easy.

## Sample Output

Total Lines: 3
Total Words: 9

Most Common Words:
apple: 2
is: 3
good: 1
tasty: 1
python: 1
easy: 1

## Testing
- Tested using a 3-line text file.
- Tested using Tamil text with UTF-8.
- Tested an empty file.
- Tested a missing file.

## Output File
report.txt

## Conclusion
This project helped me understand Python text file
reading, writing, word counting, UTF-8 encoding,
and exception handling.
"""

with open("README.md", "w", encoding="utf-8") as file:
    file.write(readme)

print("README.md created successfully!")
