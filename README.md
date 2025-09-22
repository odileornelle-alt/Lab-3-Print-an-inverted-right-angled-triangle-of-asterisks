# Lab-3-Print-an-inverted-right-angled-triangle-of-asterisks
Lab 3: Print an inverted right-angled triangle of asterisks 


// File: InvertedTriangle.java
// Author: Odile Ornelle Tientcheu
// Lab 3 - Printing an inverted right-angled triangle of asterisks
// This program prompts the user for the height of a triangle
// and prints the corresponding inverted triangle using nested loops.

import java.util.Scanner;

public class InvertedTriangle {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        // Ask the user to enter the triangle height
        System.out.print("Enter the height of the triangle: ");
        int height = scanner.nextInt();

        // Check that input is valid (positive integer)
        if (height <= 0) {
            System.out.println("Error: Height must be a positive integer.");
        } else {
            System.out.println("Inverted Right Triangle:");

            // Outer loop controls the number of rows
            for (int row = height; row >= 1; row--) {
                // Inner loop prints stars for the current row
                for (int col = 1; col <= row; col++) {
                    System.out.print("* ");
                }
                // Move to the next line after each row
                System.out.println();
            }
        }

        scanner.close();
    }
}
