# Intelligent Food Calories Calculator

This project is a simple web application built using Python and Streamlit.  
It uses the Google Gemini Pro Vision API to analyze images of food and estimate the total calories, along with a breakdown of each food item.

## Features

- Upload an image of food (.jpg, .jpeg, .png).
- Optional text input for additional instructions.
- Sends the image and prompt to Gemini Pro Vision.
- Displays:
  - Food items detected
  - Estimated calories for each item
  - Total estimated calorie intake

## Technologies Used

- Python  
- Streamlit  
- Pillow (PIL)  
- python-dotenv  
- Google Generative AI (Gemini Pro Vision)  

## Installation

1. Ensure Python is installed.
2. Install dependencies:

pip install streamlit google-generativeai python-dotenv pillow

3. Create a `.env` file in the project folder and add:

GOOGLE_API_KEY=your_gemini_api_key_here

4. Save your program code (example: `app.py`) in the same directory.

## How to Run

Run the following command inside the project folder:

streamlit run app.py

Open the URL provided by Streamlit (usually `http://localhost:8501`).

## How It Works

1. User uploads a food image.
2. Image is converted into byte format.
3. Prompt + image are sent to Gemini Pro Vision.
4. The model identifies food items and estimates calories.
5. Streamlit displays structured output.

## Example Output

1. Chapati – 120 calories  
2. Paneer Curry – 250 calories  
3. Salad – 40 calories  

Total Estimated Calories: **410 kcal**

## Limitations

- Calorie values are approximate.
- Image clarity affects food recognition.
- Not suitable for medical-grade diet analysis.

## Conclusion

The Intelligent Food Calories Calculator shows how AI can make calorie tracking simple by analyzing food images.  
Combining Streamlit and Gemini Pro Vision creates an easy-to-use nutritional analysis tool.
