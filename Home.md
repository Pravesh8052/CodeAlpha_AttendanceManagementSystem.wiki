Welcome to the CodeAlpha_AttendanceManagementSystem wiki!

import java.util.HashMap;
import java.util.Map;
import java.util.Scanner;

public class AttendanceManagementSystem {
    private Map<String, Boolean> attendanceRecords;

    public AttendanceManagementSystem() {
        this.attendanceRecords = new HashMap<>();
    }

    public void markAttendance(String studentName) {
        attendanceRecords.put(studentName, true);
        System.out.println(studentName + " is marked present.");
    }

    public void displayAttendance() {
        System.out.println("Attendance Records:");
        for (Map.Entry<String, Boolean> entry : attendanceRecords.entrySet()) {
            System.out.println(entry.getKey() + " : " + (entry.getValue() ? "Present" : "Absent"));
        }
    }

    public static void main(String[] args) {
        AttendanceManagementSystem attendanceSystem = new AttendanceManagementSystem();
        Scanner scanner = new Scanner(System.in);
        int choice;

        do {
            System.out.println("\n1. Mark Attendance");
            System.out.println("2. Display Attendance");
            System.out.println("3. Exit");
            System.out.print("Enter your choice: ");
            choice = scanner.nextInt();

            switch (choice) {
                case 1:
                    System.out.print("Enter student name: ");
                    String studentName = scanner.next();
                    attendanceSystem.markAttendance(studentName);
                    break;
                case 2:
                    attendanceSystem.displayAttendance();
                    break;
                case 3:
                    System.out.println("Exiting...");
                    break;
                default:
                    System.out.println("Invalid choice! Please enter a valid option.");
            }
        } while (choice != 3);

        scanner.close();
    }
}
