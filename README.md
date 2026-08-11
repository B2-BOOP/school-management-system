using System;
using System.Collections.Generic;
using System.Linq;

namespace SchoolManagementSystem
{
    // ============================================================
    // INTERFACE
    // ============================================================

    // Interface demonstrates Abstraction
    public interface IDisplayable
    {
        void DisplayInfo();
    }


    // ============================================================
    // ABSTRACT CLASS
    // ============================================================

    // Abstract class demonstrates Abstraction
    public abstract class Person : IDisplayable
    {
        // Encapsulation using private fields
        private int id;
        private string name;
        private string phone;

        // Properties
        public int Id
        {
            get { return id; }
            set { id = value; }
        }

        public string Name
        {
            get { return name; }
            set
            {
                if (string.IsNullOrWhiteSpace(value))
                    name = "Unknown";
                else
                    name = value;
            }
        }

        public string Phone
        {
            get { return phone; }
            set { phone = value; }
        }

        // Constructor
        public Person(int id, string name, string phone)
        {
            Id = id;
            Name = name;
            Phone = phone;
        }

        // Abstract method
        public abstract void DisplayInfo();

        // Virtual method for Polymorphism
        public virtual string GetRole()
        {
            return "Person";
        }
    }


    // ============================================================
    // STUDENT CLASS
    // ============================================================

    // Inheritance: Student inherits Person
    public class Student : Person
    {
        private string department;
        private int semester;

        public string Department
        {
            get { return department; }
            set { department = value; }
        }

        public int Semester
        {
            get { return semester; }
            set { semester = value; }
        }

        // Constructor
        public Student(
            int id,
            string name,
            string phone,
            string department,
            int semester)
            : base(id, name, phone)
        {
            Department = department;
            Semester = semester;
        }

        // Method Overriding
        public override void DisplayInfo()
        {
            Console.WriteLine("--------------------------------------");
            Console.WriteLine("Student ID   : " + Id);
            Console.WriteLine("Name         : " + Name);
            Console.WriteLine("Phone        : " + Phone);
            Console.WriteLine("Department   : " + Department);
            Console.WriteLine("Semester     : " + Semester);
            Console.WriteLine("Role         : " + GetRole());
            Console.WriteLine("--------------------------------------");
        }

        public override string GetRole()
        {
            return "Student";
        }
    }


    // ============================================================
    // TEACHER CLASS
    // ============================================================

    // Inheritance
    public class Teacher : Person
    {
        private string qualification;
        private string subject;

        public string Qualification
        {
            get { return qualification; }
            set { qualification = value; }
        }

        public string Subject
        {
            get { return subject; }
            set { subject = value; }
        }

        // Constructor
        public Teacher(
            int id,
            string name,
            string phone,
            string qualification,
            string subject)
            : base(id, name, phone)
        {
            Qualification = qualification;
            Subject = subject;
        }

        // Method Overriding
        public override void DisplayInfo()
        {
            Console.WriteLine("--------------------------------------");
            Console.WriteLine("Teacher ID   : " + Id);
            Console.WriteLine("Name         : " + Name);
            Console.WriteLine("Phone        : " + Phone);
            Console.WriteLine("Qualification: " + Qualification);
            Console.WriteLine("Subject      : " + Subject);
            Console.WriteLine("Role         : " + GetRole());
            Console.WriteLine("--------------------------------------");
        }

        public override string GetRole()
        {
            return "Teacher";
        }
    }


    // ============================================================
    // SUBJECT CLASS
    // ============================================================

    public class Subject : IDisplayable
    {
        public int SubjectId { get; set; }
        public string SubjectName { get; set; }
        public int CreditHours { get; set; }

        public Subject(int id, string name, int creditHours)
        {
            SubjectId = id;
            SubjectName = name;
            CreditHours = creditHours;
        }

        public void DisplayInfo()
        {
            Console.WriteLine("--------------------------------------");
            Console.WriteLine("Subject ID   : " + SubjectId);
            Console.WriteLine("Subject Name : " + SubjectName);
            Console.WriteLine("Credit Hours : " + CreditHours);
            Console.WriteLine("--------------------------------------");
        }
    }


    // ============================================================
    // MARKS CLASS
    // ============================================================

    public class Marks
    {
        public int StudentId { get; set; }
        public int SubjectId { get; set; }

        public double ObtainedMarks { get; set; }
        public double TotalMarks { get; set; }

        public Marks(
            int studentId,
            int subjectId,
            double obtainedMarks,
            double totalMarks)
        {
            StudentId = studentId;
            SubjectId = subjectId;
            ObtainedMarks = obtainedMarks;
            TotalMarks = totalMarks;
        }

        // Method to calculate percentage
        public double CalculatePercentage()
        {
            if (TotalMarks == 0)
                return 0;

            return (ObtainedMarks / TotalMarks) * 100;
        }

        // Method Overloading
        public double CalculatePercentage(double bonusMarks)
        {
            double totalObtained = ObtainedMarks + bonusMarks;

            if (TotalMarks == 0)
                return 0;

            return (totalObtained / TotalMarks) * 100;
        }

        public string GetGrade()
        {
            double percentage = CalculatePercentage();

            if (percentage >= 80)
                return "A+";
            else if (percentage >= 70)
                return "A";
            else if (percentage >= 60)
                return "B";
            else if (percentage >= 50)
                return "C";
            else if (percentage >= 40)
                return "D";
            else
                return "F";
        }

        public void DisplayMarks()
        {
            Console.WriteLine("--------------------------------------");
            Console.WriteLine("Student ID     : " + StudentId);
            Console.WriteLine("Subject ID     : " + SubjectId);
            Console.WriteLine("Obtained Marks : " + ObtainedMarks);
            Console.WriteLine("Total Marks    : " + TotalMarks);
            Console.WriteLine("Percentage     : " +
                              CalculatePercentage().ToString("0.00") + "%");
            Console.WriteLine("Grade          : " + GetGrade());
            Console.WriteLine("--------------------------------------");
        }
    }


    // ============================================================
    // ATTENDANCE CLASS
    // ============================================================

    public class Attendance
    {
        public int StudentId { get; set; }

        public int PresentDays { get; set; }

        public int TotalDays { get; set; }

        public Attendance(
            int studentId,
            int presentDays,
            int totalDays)
        {
            StudentId = studentId;
            PresentDays = presentDays;
            TotalDays = totalDays;
        }

        public double GetAttendancePercentage()
        {
            if (TotalDays == 0)
                return 0;

            return ((double)PresentDays / TotalDays) * 100;
        }

        public void DisplayAttendance()
        {
            Console.WriteLine("--------------------------------------");
            Console.WriteLine("Student ID    : " + StudentId);
            Console.WriteLine("Present Days  : " + PresentDays);
            Console.WriteLine("Total Days    : " + TotalDays);
            Console.WriteLine("Attendance    : " +
                GetAttendancePercentage().ToString("0.00") + "%");
            Console.WriteLine("--------------------------------------");
        }
    }


    // ============================================================
    // SCHOOL CLASS
    // ============================================================

    public class School
    {
        // Collections
        private List<Student> students = new List<Student>();
        private List<Teacher> teachers = new List<Teacher>();
        private List<Subject> subjects = new List<Subject>();
        private List<Marks> marks = new List<Marks>();
        private List<Attendance> attendance = new List<Attendance>();

        // Static member
        public static string SchoolName = "City Public School";


        // ========================================================
        // STUDENT METHODS
        // ========================================================

        public void AddStudent(Student student)
        {
            students.Add(student);
            Console.WriteLine("\nStudent added successfully!");
        }

        public void ViewStudents()
        {
            Console.WriteLine("\n========== STUDENT LIST ==========");

            if (students.Count == 0)
            {
                Console.WriteLine("No students found.");
                return;
            }

            foreach (Student student in students)
            {
                student.DisplayInfo();
            }
        }

        public void SearchStudent(int id)
        {
            Student student = students.FirstOrDefault(s => s.Id == id);

            if (student != null)
            {
                Console.WriteLine("\nStudent Found:");
                student.DisplayInfo();
            }
            else
            {
                Console.WriteLine("\nStudent not found.");
            }
        }

        public void DeleteStudent(int id)
        {
            Student student = students.FirstOrDefault(s => s.Id == id);

            if (student != null)
            {
                students.Remove(student);
                Console.WriteLine("\nStudent deleted successfully!");
            }
            else
            {
                Console.WriteLine("\nStudent not found.");
            }
        }


        // ========================================================
        // TEACHER METHODS
        // ========================================================

        public void AddTeacher(Teacher teacher)
        {
            teachers.Add(teacher);
            Console.WriteLine("\nTeacher added successfully!");
        }

        public void ViewTeachers()
        {
            Console.WriteLine("\n========== TEACHER LIST ==========");

            if (teachers.Count == 0)
            {
                Console.WriteLine("No teachers found.");
                return;
            }

            foreach (Teacher teacher in teachers)
            {
                teacher.DisplayInfo();
            }
        }


        // ========================================================
        // SUBJECT METHODS
        // ========================================================

        public void AddSubject(Subject subject)
        {
            subjects.Add(subject);
            Console.WriteLine("\nSubject added successfully!");
        }

        public void ViewSubjects()
        {
            Console.WriteLine("\n========== SUBJECT LIST ==========");

            if (subjects.Count == 0)
            {
                Console.WriteLine("No subjects found.");
                return;
            }

            foreach (Subject subject in subjects)
            {
                subject.DisplayInfo();
            }
        }


        // ========================================================
        // MARKS METHODS
        // ========================================================

        public void AddMarks(Marks mark)
        {
            marks.Add(mark);
            Console.WriteLine("\nMarks added successfully!");
        }

        public void ViewMarks()
        {
            Console.WriteLine("\n========== MARKS ==========");

            if (marks.Count == 0)
            {
                Console.WriteLine("No marks found.");
                return;
            }

            foreach (Marks mark in marks)
            {
                mark.DisplayMarks();
            }
        }

        public void ViewStudentMarks(int studentId)
        {
            var studentMarks = marks
                .Where(m => m.StudentId == studentId)
                .ToList();

            if (studentMarks.Count == 0)
            {
                Console.WriteLine("\nNo marks found for this student.");
                return;
            }

            foreach (Marks mark in studentMarks)
            {
                mark.DisplayMarks();
            }
        }


        // ========================================================
        // ATTENDANCE METHODS
        // ========================================================

        public void AddAttendance(Attendance record)
        {
            attendance.Add(record);
            Console.WriteLine("\nAttendance added successfully!");
        }

        public void ViewAttendance()
        {
            Console.WriteLine("\n========== ATTENDANCE ==========");

            if (attendance.Count == 0)
            {
                Console.WriteLine("No attendance records found.");
                return;
            }

            foreach (Attendance record in attendance)
            {
                record.DisplayAttendance();
            }
        }


        // ========================================================
        // DASHBOARD
        // ========================================================

        public void ShowDashboard()
        {
            Console.WriteLine("\n======================================");
            Console.WriteLine("       SCHOOL MANAGEMENT SYSTEM");
            Console.WriteLine("======================================");

            Console.WriteLine("School Name : " + SchoolName);
            Console.WriteLine("Students    : " + students.Count);
            Console.WriteLine("Teachers    : " + teachers.Count);
            Console.WriteLine("Subjects    : " + subjects.Count);
            Console.WriteLine("Mark Records: " + marks.Count);
            Console.WriteLine("Attendance  : " + attendance.Count);

            Console.WriteLine("======================================");
        }
    }


    // ============================================================
    // PROGRAM CLASS
    // ============================================================

    internal class Program
    {
        static School school = new School();

        static void Main(string[] args)
        {
            Console.Title = "School Management System";

            // Add sample data
            AddSampleData();

            while (true)
            {
                Console.Clear();

                Console.WriteLine("==============================================");
                Console.WriteLine("        SCHOOL MANAGEMENT SYSTEM");
                Console.WriteLine("==============================================");

                Console.WriteLine("1. Student Management");
                Console.WriteLine("2. Teacher Management");
                Console.WriteLine("3. Subject Management");
                Console.WriteLine("4. Marks Management");
                Console.WriteLine("5. Attendance Management");
                Console.WriteLine("6. Dashboard");
                Console.WriteLine("0. Exit");

                Console.WriteLine("==============================================");

                Console.Write("Enter your choice: ");

                string choice = Console.ReadLine();

                switch (choice)
                {
                    case "1":
                        StudentMenu();
                        break;

                    case "2":
                        TeacherMenu();
                        break;

                    case "3":
                        SubjectMenu();
                        break;

                    case "4":
                        MarksMenu();
                        break;

                    case "5":
                        AttendanceMenu();
                        break;

                    case "6":
                        Console.Clear();
                        school.ShowDashboard();
                        Pause();
                        break;

                    case "0":
                        Console.WriteLine("\nThank you for using the system!");
                        return;

                    default:
                        Console.WriteLine("\nInvalid choice!");
                        Pause();
                        break;
                }
            }
        }


        // ========================================================
        // STUDENT MENU
        // ========================================================

        static void StudentMenu()
        {
            while (true)
            {
                Console.Clear();

                Console.WriteLine("========== STUDENT MANAGEMENT ==========");
                Console.WriteLine("1. Add Student");
                Console.WriteLine("2. View Students");
                Console.WriteLine("3. Search Student");
                Console.WriteLine("4. Delete Student");
                Console.WriteLine("0. Back");

                Console.Write("\nEnter choice: ");

                string choice = Console.ReadLine();

                switch (choice)
                {
                    case "1":
                        AddStudent();
                        break;

                    case "2":
                        Console.Clear();
                        school.ViewStudents();
                        Pause();
                        break;

                    case "3":
                        Console.Write("\nEnter Student ID: ");
                        int searchId = ReadInt();

                        school.SearchStudent(searchId);
                        Pause();
                        break;

                    case "4":
                        Console.Write("\nEnter Student ID: ");
                        int deleteId = ReadInt();

                        school.DeleteStudent(deleteId);
                        Pause();
                        break;

                    case "0":
                        return;

                    default:
                        Console.WriteLine("\nInvalid choice!");
                        Pause();
                        break;
                }
            }
        }


        static void AddStudent()
        {
            Console.Clear();

            Console.WriteLine("========== ADD STUDENT ==========");

            Console.Write("Student ID: ");
            int id = ReadInt();

            Console.Write("Student Name: ");
            string name = Console.ReadLine();

            Console.Write("Phone: ");
            string phone = Console.ReadLine();

            Console.Write("Department: ");
            string department = Console.ReadLine();

            Console.Write("Semester: ");
            int semester = ReadInt();

            Student student = new Student(
                id,
                name,
                phone,
                department,
                semester
            );

            school.AddStudent(student);

            Pause();
        }


        // ========================================================
        // TEACHER MENU
        // ========================================================

        static void TeacherMenu()
        {
            while (true)
            {
                Console.Clear();

                Console.WriteLine("========== TEACHER MANAGEMENT ==========");
                Console.WriteLine("1. Add Teacher");
                Console.WriteLine("2. View Teachers");
                Console.WriteLine("0. Back");

                Console.Write("\nEnter choice: ");

                string choice = Console.ReadLine();

                switch (choice)
                {
                    case "1":
                        AddTeacher();
                        break;

                    case "2":
                        Console.Clear();
                        school.ViewTeachers();
                        Pause();
                        break;

                    case "0":
                        return;

                    default:
                        Console.WriteLine("\nInvalid choice!");
                        Pause();
                        break;
                }
            }
        }


        static void AddTeacher()
        {
            Console.Clear();

            Console.WriteLine("========== ADD TEACHER ==========");

            Console.Write("Teacher ID: ");
            int id = ReadInt();

            Console.Write("Teacher Name: ");
            string name = Console.ReadLine();

            Console.Write("Phone: ");
            string phone = Console.ReadLine();

            Console.Write("Qualification: ");
            string qualification = Console.ReadLine();

            Console.Write("Subject: ");
            string subject = Console.ReadLine();

            Teacher teacher = new Teacher(
                id,
                name,
                phone,
                qualification,
                subject
            );

            school.AddTeacher(teacher);

            Pause();
        }


        // ========================================================
        // SUBJECT MENU
        // ========================================================

        static void SubjectMenu()
        {
            while (true)
            {
                Console.Clear();

                Console.WriteLine("========== SUBJECT MANAGEMENT ==========");
                Console.WriteLine("1. Add Subject");
                Console.WriteLine("2. View Subjects");
                Console.WriteLine("0. Back");

                Console.Write("\nEnter choice: ");

                string choice = Console.ReadLine();

                switch (choice)
                {
                    case "1":
                        AddSubject();
                        break;

                    case "2":
                        Console.Clear();
                        school.ViewSubjects();
                        Pause();
                        break;

                    case "0":
                        return;

                    default:
                        Console.WriteLine("\nInvalid choice!");
                        Pause();
                        break;
                }
            }
        }


        static void AddSubject()
        {
            Console.Clear();

            Console.WriteLine("========== ADD SUBJECT ==========");

            Console.Write("Subject ID: ");
            int id = ReadInt();

            Console.Write("Subject Name: ");
            string name = Console.ReadLine();

            Console.Write("Credit Hours: ");
            int creditHours = ReadInt();

            Subject subject = new Subject(
                id,
                name,
                creditHours
            );

            school.AddSubject(subject);

            Pause();
        }


        // ========================================================
        // MARKS MENU
        // ========================================================

        static void MarksMenu()
        {
            while (true)
            {
                Console.Clear();

                Console.WriteLine("========== MARKS MANAGEMENT ==========");
                Console.WriteLine("1. Add Marks");
                Console.WriteLine("2. View All Marks");
                Console.WriteLine("3. View Student Marks");
                Console.WriteLine("0. Back");

                Console.Write("\nEnter choice: ");

                string choice = Console.ReadLine();

                switch (choice)
                {
                    case "1":
                        AddMarks();
                        break;

                    case "2":
                        Console.Clear();
                        school.ViewMarks();
                        Pause();
                        break;

                    case "3":
                        Console.Write("\nEnter Student ID: ");
                        int studentId = ReadInt();

                        Console.Clear();

                        school.ViewStudentMarks(studentId);

                        Pause();
                        break;

                    case "0":
                        return;

                    default:
                        Console.WriteLine("\nInvalid choice!");
                        Pause();
                        break;
                }
            }
        }


        static void AddMarks()
        {
            Console.Clear();

            Console.WriteLine("========== ADD MARKS ==========");

            Console.Write("Student ID: ");
            int studentId = ReadInt();

            Console.Write("Subject ID: ");
            int subjectId = ReadInt();

            Console.Write("Obtained Marks: ");
            double obtained = ReadDouble();

            Console.Write("Total Marks: ");
            double total = ReadDouble();

            if (obtained > total)
            {
                Console.WriteLine("\nObtained marks cannot be greater than total marks.");
                Pause();
                return;
            }

            Marks mark = new Marks(
                studentId,
                subjectId,
                obtained,
                total
            );

            school.AddMarks(mark);

            Console.WriteLine(
                "Percentage: " +
                mark.CalculatePercentage().ToString("0.00") +
                "%"
            );

            Console.WriteLine("Grade: " + mark.GetGrade());

            Pause();
        }


        // ========================================================
        // ATTENDANCE MENU
        // ========================================================

        static void AttendanceMenu()
        {
            while (true)
            {
                Console.Clear();

                Console.WriteLine("========== ATTENDANCE MANAGEMENT ==========");
                Console.WriteLine("1. Add Attendance");
                Console.WriteLine("2. View Attendance");
                Console.WriteLine("0. Back");

                Console.Write("\nEnter choice: ");

                string choice = Console.ReadLine();

                switch (choice)
                {
                    case "1":
                        AddAttendance();
                        break;

                    case "2":
                        Console.Clear();
                        school.ViewAttendance();
                        Pause();
                        break;

                    case "0":
                        return;

                    default:
                        Console.WriteLine("\nInvalid choice!");
                        Pause();
                        break;
                }
            }
        }


        static void AddAttendance()
        {
            Console.Clear();

            Console.WriteLine("========== ADD ATTENDANCE ==========");

            Console.Write("Student ID: ");
            int studentId = ReadInt();

            Console.Write("Total Days: ");
            int totalDays = ReadInt();

            Console.Write("Present Days: ");
            int presentDays = ReadInt();

            if (presentDays > totalDays)
            {
                Console.WriteLine(
                    "\nPresent days cannot be greater than total days."
                );

                Pause();
                return;
            }

            Attendance record = new Attendance(
                studentId,
                presentDays,
                totalDays
            );

            school.AddAttendance(record);

            Console.WriteLine(
                "Attendance: " +
                record.GetAttendancePercentage().ToString("0.00") +
                "%"
            );

            Pause();
        }


        // ========================================================
        // SAMPLE DATA
        // ========================================================

        static void AddSampleData()
        {
            school.AddStudent(
                new Student(
                    101,
                    "Ali Khan",
                    "03001234567",
                    "BSCS",
                    7
                )
            );

            school.AddStudent(
                new Student(
                    102,
                    "Ahmed Raza",
                    "03111234567",
                    "BSCS",
                    6
                )
            );

            school.AddTeacher(
                new Teacher(
                    201,
                    "Dr. Usman",
                    "03221234567",
                    "MS Computer Science",
                    "OOP"
                )
            );

            school.AddTeacher(
                new Teacher(
                    202,
                    "Mr. Hassan",
                    "03331234567",
                    "MS Software Engineering",
                    "Database"
                )
            );

            school.AddSubject(
                new Subject(
                    301,
                    "Object Oriented Programming",
                    3
                )
            );

            school.AddSubject(
                new Subject(
                    302,
                    "Database Systems",
                    3
                )
            );

            school.AddMarks(
                new Marks(
                    101,
                    301,
                    85,
                    100
                )
            );

            school.AddAttendance(
                new Attendance(
                    101,
                    18,
                    20
                )
            );
        }


        // ========================================================
        // INPUT METHODS
        // ========================================================

        static int ReadInt()
        {
            int value;

            while (!int.TryParse(Console.ReadLine(), out value))
            {
                Console.Write("Enter a valid number: ");
            }

            return value;
        }


        static double ReadDouble()
        {
            double value;

            while (!double.TryParse(Console.ReadLine(), out value))
            {
                Console.Write("Enter a valid number: ");
            }

            return value;
        }


        static void Pause()
        {
            Console.WriteLine("\nPress any key to continue...");
            Console.ReadKey();
        }
    }
}
