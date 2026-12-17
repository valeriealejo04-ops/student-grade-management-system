<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Student Grade Management System</title>
</head>
<body>

<h1>Student Grade Management System</h1>

<h2>1. Student Information</h2>
<?php
// Store student information
$studentName = "Roxanne C. Mag-aso";
$age = 18;
$course = "BS Information Systems";
$yearLevel = "1st Year";
$attendance = 95;

// Display student information
echo "Student Name: " . $studentName . "<br>";
echo "Age: " . $age . "<br>";
echo "Course: " . $course . "<br>";
echo "Year Level: " . $yearLevel . "<br>";
echo "Attendance: " . $attendance . "%<br>";
?>

<h2>2. Student Data Types</h2>
<?php
// Demonstrate PHP data types
$fullName = "Roxanne C. Mag-aso"; //string
$studentAge = 18;                 //integer
$height = 1.40;                   //float
$isIrregular = false;             //bolian
$middleName = null;               //NULL

echo "Name: " . $fullName . "<br>";
echo "Age: " . $studentAge . "<br>";
echo "Height: " . $height . "<br>";

echo "Irregular Student: ";
var_dump($isIrregular);
echo "<br>";

echo "Middle Name: ";
var_dump($middleName);
echo "<br>";
?>

<h2>3. Student Subjects and Grades</h2>
<?php
// Store subjects and grades
$subjects = array(
    "ICT" => 90,
    "Programming" => 85,
    "IOC" => 88
);

// Display subjects and grades
foreach ($subjects as $subject => $grade) {
    echo "Subject: " . $subject . " - Grade: " . $grade . "<br>";
}
?>

<h2>4. Grade Computation Using Operators</h2>
<?php
// Calculate total and average grades
$grade1 = 90;
$grade2 = 85;
$grade3 = 88;

$total = $grade1 + $grade2 + $grade3;
$average = $total / 3;

echo "Total Grades: " . $total . "<br>";
echo "Average Grade: " . $average . "<br>";

// Demonstrate arithmetic operators
echo "Addition Example: " . ($grade1 + $grade2) . "<br>";
echo "Subtraction Example: " . ($grade1 - $grade2) . "<br>";
echo "Multiplication Example: " . ($grade1 * $grade2) . "<br>";
echo "Division Example: " . ($grade1 / $grade2) . "<br>";
echo "Modulus Example: " . ($grade1 % $grade2) . "<br>";
?>

<h2>5. Grade Evaluation Using Conditional Statements</h2>
<?php
// Evaluate student grade
$score = 85;

echo "Student Score: " . $score . "<br>";

if ($score >= 90) {
    echo "Remark: Excellent";
} elseif ($score >= 80) {
    echo "Remark: Very Good";
} elseif ($score >= 75) {
    echo "Remark: Passed";
} else {
    echo "Remark: Failed";
}

echo "<br>";

// Evaluate student attendance
if ($attendance >= 90) {
    echo "Attendance: Excellent<br>";
} elseif ($attendance >= 75) {
    echo "Attendance: Satisfactory<br>";
} else {
    echo "Attendance: Needs Improvement<br>";
}

// Demonstrate nested if statement
if ($score >= 75) {
    if ($attendance >= 90) {
        echo "Result: Passed with Excellent Attendance<br>";
    } else {
        echo "Result: Passed<br>";
    }
} else {
    echo "Result: Failed<br>";
}
?>

<h2>6. Student Records Using Arrays</h2>

<h3>Indexed Array</h3>
<?php
// Store student names in an indexed array
$studentNames = array(
    "Roxanne C. Mag-aso",
    "Louie Jane Aberina",
    "Valirie Alejo",
    "Luzoriane Robelle Tabac"
);

// Display student names
foreach ($studentNames as $name) {
    echo "Student: " . $name . "<br>";
}
?>

<h3>Associative Array</h3>
<?php
// Store student information in an associative array
$student = array(
    "name" => "Roxanne C. Mag-aso",
    "age" => 18,
    "course" => "BS Information Systems",
    "grade" => 88
);

echo "Name: " . $student["name"] . "<br>";
echo "Age: " . $student["age"] . "<br>";
echo "Course: " . $student["course"] . "<br>";
echo "Grade: " . $student["grade"] . "<br>";
?>

<h3>Multidimensional Array</h3>
<?php
// Store multiple student records
$studentRecords = array(
    array("Roxanne C. Mag-aso", 90),
    array("Louie Jane Aberina", 85),
    array("Valirie Alejo", 88),
    array("Luzoriane Robelle Tabac", 92)
);

// Display student records
foreach ($studentRecords as $record) {
    echo "Student: " . $record[0];
    echo " - Average: " . $record[1] . "<br>";
}
?>

<h3>Array Count and Sum</h3>
<?php
// Count and calculate all grades
$allGrades = array(90, 85, 88, 92);

echo "Total Students: " . count($allGrades) . "<br>";
echo "Total Grades: " . array_sum($allGrades) . "<br>";
?>

<h2>7. Grade Processing Using Loops</h2>

<h3>For Loop</h3>
<?php
// Display students using for loop
for ($i = 0; $i < count($studentNames); $i++) {
    echo "Student Number " . ($i + 1) . ": ";
    echo $studentNames[$i] . "<br>";
}
?>

<h3>While Loop</h3>
<?php
// Display grades using while loop
$count = 0;

while ($count < count($allGrades)) {
    echo "Grade: " . $allGrades[$count] . "<br>";
    $count++;
}
?>

<h3>Do-While Loop</h3>
<?php
// Display students using do-while loop
$count = 0;

do {
    echo "Processing Student: " . $studentNames[$count] . "<br>";
    $count++;
} while ($count < count($studentNames));
?>

<h3>Foreach Loop</h3>
<?php
// Display subjects using foreach loop
foreach ($subjects as $subject => $grade) {
    echo $subject . ": " . $grade . "<br>";
}
?>

<h3>Nested Loop - Student Grades</h3>
<?php
// Display grades using nested loops
$gradesPerStudent = array(
    array(90, 85, 88),
    array(85, 80, 90),
    array(88, 87, 89)
);

for ($i = 0; $i < count($gradesPerStudent); $i++) {
    echo "Student " . ($i + 1) . "<br>";

    for ($j = 0; $j < count($gradesPerStudent[$i]); $j++) {
        echo "Subject " . ($j + 1) . ": ";
        echo $gradesPerStudent[$i][$j] . "<br>";
    }
}
?>

<h3>Nested Loop - Grade Pattern</h3>
<?php
// Display star pattern using nested loops
for ($i = 1; $i <= 5; $i++) {
    for ($j = 1; $j <= $i; $j++) {
        echo "* ";
    }
    echo "<br>";
}
?>

<h3>Break Statement</h3>
<?php
// Stop loop when grade is below 85
foreach ($allGrades as $grade) {
    if ($grade < 85) {
        break;
    }

    echo "Qualified Grade: " . $grade . "<br>";
}
?>

<h3>Continue Statement</h3>
<?php
// Skip grades below 85
foreach ($allGrades as $grade) {
    if ($grade < 85) {
        continue;
    }

    echo "Grade of 85 and above: " . $grade . "<br>";
}
?>

<h2>8. Functions for Grade Management</h2>

<h3>Function with Parameters</h3>
<?php
// Display student name using a function
function displayStudent($name) {
    echo "Student Name: " . $name . "<br>";
}

displayStudent("Roxanne C. Mag-aso");
?>

<h3>Function with Default Parameter</h3>
<?php
// Demonstrate default parameter
function studentRemark($remark = "No Remark") {
    echo "Remark: " . $remark . "<br>";
}

studentRemark();
studentRemark("Passed");
?>

<h3>Function to Calculate Square</h3>
<?php
// Return the square of a number
function square($number) {
    return $number * $number;
}

echo "Square of Grade 9: " . square(9) . "<br>";
?>

<h3>Function to Calculate Average</h3>
<?php
// Calculate average using a function
function calculateAverage($grade1, $grade2, $grade3) {
    $total = $grade1 + $grade2 + $grade3;
    return $total / 3;
}

$studentAverage = calculateAverage(90, 85, 88);

echo "Student Average: " . $studentAverage . "<br>";
?>

<h3>Grade Remark Function</h3>
<?php
// Return student grade remark
function gradeRemark($grade) {
    if ($grade >= 75) {
        return "Passed";
    } else {
        return "Failed";
    }
}

echo "Grade: " . $studentAverage . "<br>";
echo "Result: " . gradeRemark($studentAverage) . "<br>";
?>

<h2>9. Student Information Using Classes and Methods</h2>
<?php
// Create student information class
class StudentInfo {

    public $name;
    public $age;
    public $course;

    // Initialize student information
    function __construct($name, $age, $course) {
        $this->name = $name;
        $this->age = $age;
        $this->course = $course;
    }

    // Display student information
    function displayInfo() {
        echo "Student Name: " . $this->name . "<br>";
        echo "Age: " . $this->age . "<br>";
        echo "Course: " . $this->course . "<br>";
    }
}

// Create student object
$student1 = new StudentInfo(
    "Roxanne C. Mag-aso",
    18,
    "BS Information Systems"
);

$student1->displayInfo();
?>

<h2>10. Overall Student Grade Summary</h2>
<?php
// Calculate overall class average
$totalStudents = count($allGrades);
$totalGrades = array_sum($allGrades);
$overallAverage = $totalGrades / $totalStudents;

echo "Total Students: " . $totalStudents . "<br>";
echo "Total Grades: " . $totalGrades . "<br>";
echo "Overall Average: " . $overallAverage . "<br>";

// Display overall class result
if ($overallAverage >= 75) {
    echo "Class Result: Passed";
} else {
    echo "Class Result: Failed";
}
?>

</body>
</html>
