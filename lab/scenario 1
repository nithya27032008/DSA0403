import numpy as np

student_scores = np.array([
    [85, 90, 78, 88],
    [92, 85, 80, 75],
    [76, 95, 88, 82],
    [89, 87, 92, 90]
])

avg = np.mean(student_scores, axis=0)

subjects = ["Math", "Science", "English", "History"]

for i in range(4):
    print(subjects[i], "Average:", avg[i])

highest = np.argmax(avg)

print("Subject with highest average:", subjects[highest])
