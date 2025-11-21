## Kaggle Hackathon - Data Analytics Lab

### Name: Harika 
### Roll Number: DA25C024 

#### Documentation: 
##### This project focuses on predicting the LLM Judge Scores (0–10) for AI-generated responses. As LLMs scale in real-world applications, manual evaluation is no longer feasible for billions of outputs.

#### We develop an automated scoring framework based on:
- Multilingual text embeddings
- Evalaution metric embeddings
- Ensemble learning + stacking
- Balanced learning + stacking
- Advanced calibration for low frequency scores
  
### Folder Structure
- `Kaggle_Assignment_Best_Result.ipynb` → Main Jupyter Notebook with all solutions
- `train_data.json` -> file of the training dataset
- `test_data.json` -> file of the testing dataset
- `metric_name_embeddings.npy` -> Pre-computed embeddings for metric defintions
- `metric_names.json` -> Names mapped to embedding rows
- `submission_final_improved.csv` -> Final kaggle format submission
- `README.md` → documentation of the submission  

##### Just need to run Kaggle_Assignment_Best_Result.ipynb file keeping the downloaded dataset intact.
