# Student Marks using Array

# Create an empty list (array)
marks = []

n = int(input("Enter number of students: "))

# Insert elements into array
for i in range(n):
    m = int(input("Enter mark: "))
    marks.append(m)

# Display the array
print("Marks List:", marks)

# Find total and average
total = sum(marks)
average = total / n

print("Total Marks =", total)
print("Average Marks =", average)

# Search element
search = int(input("Enter mark to search: "))

if search in marks:
    print("Mark found in array")
else:
    print("Mark not found in array")# Data-structure-practical-program-2
