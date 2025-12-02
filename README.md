def student_details(name, std_id, course, year,fee):
    result = (
        f"Employee Name: {name}\n"
        f"Employee ID: {std_id}\n"
        f"course: {course}\n"
        f"year: {year}\n"
        f"fee: {fee}\n"
    )
    return result
if __name__ == "__main__":
    name = "Tanvi"
    std_id = "E1001"
    course = "BCA"
    year = 2025
    fee = 5000
    print(student_details(name, std_id, course,year,fee)
