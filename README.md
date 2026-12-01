# Predicting loan application approval

Can a model reproduce the approval decision recorded on a loan application? I used the 614 labeled applications in this project to compare logistic regression and a random forest. The target is `Loan_Status`, the recorded approval decision. The training file does not track whether a borrower later repaid the loan.

| Model | Correct on 154 held-out applications | Accuracy |
| --- | ---: | ---: |
| Always predict the most common training label | 100 | 64.9% |
| Logistic regression | 120 | 77.9% |
| Random forest | 118 | 76.6% |

Both models were evaluated on the same 154 applications. Missing-value replacements, scaling, and category encoding were fitted on the other 460. Logistic regression got two more decisions right than the forest on this split. The confusion table in the notebook shows which decisions it missed.

[Open the analysis](The%20One.ipynb) · [Inspect the labeled data](train_data.csv)

To rerun it, open the notebook from the repository root with pandas, NumPy, Matplotlib, and scikit-learn 1.2 or later. The last section is an optional TensorFlow neural network. Its score is separate from the comparison above.

The unlabeled `test_data.csv` is separate from the 154-row holdout. A third file, `data.csv`, contains repayment records and was not used for these results.
