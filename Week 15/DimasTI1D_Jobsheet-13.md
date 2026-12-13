# JOBSHEET 13 - JOBSHEET LATIHAN

**Identitas Mahasiswa:**
* **Nama:** Dimas Wahyu Ramadhani
* **NIM:** 264107020104
* **Kelas / No. Presensi:** 1D / 12

___

## 1. TUJUAN PRAKTIKUM

Berikut adalah tujuan pelaksanaan praktikum pada bab ini:

1. Mahasiswa mampu mereview konsep array 1 dimensi, array 2 dimensi, dan function dalam bahasa Java.
2. Mahasiswa mampu memilih struktur array yang tepay (1 dimensi atau 2 dimensi) sesuai kebutuhan studi kasus.
3. Mahasiswa mampu memisahkan logika program ke dalam function yang dipanggil dari main.
- - -

## 2. TUGAS
### 2.1 Tugas 1: Evaluasi Kecepatan Internet Satu Pelanggan
#### 2.1.1 Kode Program Java
```java
import java.util.Scanner;

public class Internet {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);

        double[] testResult = new double[5];
        int failedCount = 0;

        for (int i = 0; i < testResult.length; i++) {
            System.out.print("Test " + (i + 1) + "(Mbps): ");
            testResult[i] = sc.nextDouble();
            if (testResult[i] == 0) {
                failedCount++;
            }
        }

        System.out.println("Failed tests: " + failedCount);
        double avg = calculateAverage(testResult, failedCount);
        System.out.println("Success test average: " + avg);
        String status = determineStatus(avg);
        System.out.println("Status: "+ status);
        sc.close();
    }

    static double calculateAverage(double[] testResult, int failedCount) {
        double total = 0;
        int successCount = testResult.length - failedCount;
        for (double value : testResult) {
            total += value;
        }
        if (successCount == 0) {
            return 0;
        }
        return total / successCount;
    }

    static String determineStatus(double average) {
        String status = " ";
        if (average<20) {
            status = "NOT ACCEPTABLE";
        } else {
            status = "ACCEPTABLE";
        }
        return  status;
    }
}
```

#### 2.1.2 Hasil Running
Berikut adalah contoh tampilan *output* setelah program dijalankan:

[Percobaan 1](Internet.png)

---

### 2.2 Tugas 2: Rekap Jam Kerja Beberapa Pegawai
#### 2.2.1 Kode Program Java
```java
import java.util.Scanner;

public class Employee12 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Scanner sc1 = new Scanner(System.in);
        System.out.print("Input number of employees: ");
        int numberOfEmployees = sc.nextInt();

        int[][] hours = new int[numberOfEmployees][5];
        int[] dayTotals = new int [5];

        for (int e = 0; e < numberOfEmployees; e++) {
            System.out.print("\nInput name: ");
            String name = sc1.nextLine();
            int totalHours = 0;
			for(int d=0;d<5;d++){
				int h = 0;
				while(true){
					System.out.print("Working hour for day "+(d+1)+": ");
					h = sc.nextInt();
					if(h<0||h>12){
						System.out.println("Invalid input!");
					}else{
						break;
					}
				}
				hours[e][d] = h;
				totalHours = totalHours+h;
				dayTotals[d] = dayTotals[d]+h;
			}
			System.out.println("\nName: " + name);
            System.out.println("Total hours: " + totalHours);
			int maxHour = findMaxHours(hours[e]);
			String status = determineOvertimeStatus(totalHours);
			System.out.println("Max hour: "+maxHour);
			System.out.println("Overtime status: "+status);
		}

        //print dayTotals
		for(int d=0;d<5;d++){
			System.out.println("Total work hours of day "+(d+1)+": "+dayTotals[d]);
		}
		//print highest day
		int max = dayTotals[0];
		int idxMax = 0;
		for(int i=1;i<dayTotals.length;i++){
			if(dayTotals[i]>max){
				max=dayTotals[i];
				idxMax=i;
			}
		}
		System.out.println("Max hours from all employees: "+max+", at day "+(idxMax+1));
        sc.close();
        sc1.close();
    }

    static int findMaxHours(int[] workHours){
		int max = workHours[0];
		for(int i=1;i<workHours.length;i++){
			if(workHours[i]>max){
				max=workHours[i];
			}
		}
		return max;
	}

    static String determineOvertimeStatus(int totalHours){
		if(totalHours>40)
			return "OVERTIME";
		else
			return "NO OVERTIME";
	}
}
```

#### 2.2.2 Hasil Running
Berikut adalah contoh tampilan *output* setelah program dijalankan:

[Percobaan 2](Employee.png)

---

### 2.3 Tugas 3: Rekap Nilai Mahasiswa Menggunakan Function
#### 2.3.1 Kode Program Java
```java
import java.util.Scanner;

public class StudentGrade12 {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Scanner sc1 = new Scanner(System.in);

        String name, status;
        int totalStudent = 0;
        int studentsPass = 0;
        int studentsFail = 0;
        double quiz, midterm, finalExamScores, totalAssignment, finalScoreAssignment, finalGrade; 
        double[] assignment = new double[5];

        System.out.println("==== STUDENT GRADE INPUT ====");
        do {
            System.out.print("Input name student: ");
            name = sc1.nextLine();
            do {
               System.out.print("Input Quiz score: "); 
               quiz = sc.nextDouble();
               if (quiz < 0 || quiz > 100) {
                System.out.println("Invalid score! The score must be between 0-100.");
               }
            } while (quiz < 0 || quiz > 100);

            do {
                System.out.print("Input Midterm score: ");
                midterm = sc.nextDouble();
                if (midterm < 0 || midterm > 100) {
                    System.out.println("Invalid score! The score must be between 0-100.");
                }
            } while (midterm < 0 || midterm > 100);

            do {
                System.out.print("Input FInal Exam score: ");
                finalExamScores = sc.nextDouble();
                if (finalExamScores < 0 || finalExamScores > 100) {
                    System.out.println("Invalid score! The score must be between 0-100.");
                }
            } while (finalExamScores < 0 || finalExamScores > 100);

            totalAssignment = 0;
            for (int i = 0; i < assignment.length; i++) {
                System.out.print("Input score Assignment " + (i + 1) + " : ");
                assignment[i] = sc.nextDouble();
                if (assignment[i] < 0 || assignment[i] > 100) {
                    System.out.println("Invalid score! Please input again.");
                    i--;
                    continue;
                }
                totalAssignment += assignment[i];
            }
            
            finalScoreAssignment = totalAssignment / assignment.length;

            finalGrade =calculateFinalGrade(quiz, midterm, finalExamScores, finalScoreAssignment);
            status = determineStatus(finalGrade);

            System.out.println("\n==== STUDENT GRADE RESULT ====");
            System.out.println("Student name: " + name);
            System.out.printf("Final grade: %.2f%n", finalGrade);
            System.out.println("Status: " + status);

            totalStudent++;

            if (status.equalsIgnoreCase("PASS")) {
                studentsPass++;
            }
            if (status.equalsIgnoreCase("FAIL")) {
                studentsFail++;
            }

            System.out.print("\nAdd another student? (y/n): ");
            name = sc1.nextLine();
        } while (name.equalsIgnoreCase("y"));

        System.out.println("\n ==== FINAL SUMMARY ====");
        System.out.println("Total Students: " + totalStudent);
        System.out.println("Passed Students: " + studentsPass);
        System.out.println("Failed Students: " + studentsFail);
        sc.close();
        sc1.close();
    }

    public static double calculateFinalGrade(double quiz, double midterm, double finalExamScores, double finalScoreAssignment) {
        double finalGrade = (0.35 * quiz) + (0.15 * midterm) + (0.30 * finalExamScores) + (0.20 * finalScoreAssignment);
        return finalGrade;
    }

    public static String determineStatus(double finalGrade) {
        String status;
        if (finalGrade > 50) {
            status = "PASS";
        } else {
            status = "FAIL";
        }
        return status;
    }
}
```

#### 2.3.2 Hasil Running
Berikut adalah contoh tampilan *output* setelah program dijalankan:

[Percobaan 3](StudentGrade.png)

---