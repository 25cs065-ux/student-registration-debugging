# Student Registration – Debugging Practical Task 1

## About

This repository contains my corrected **Student Registration Form** for the Internal Practical Examination – Task 1.

The original HTML file contained several errors in **HTML, CSS, and JavaScript**. I identified and corrected the errors while keeping the original program structure.

## Technologies Used

- HTML5
- CSS3
- JavaScript

## Bugs Corrected

The following errors were identified and corrected:

### Simple Level
- **S1** – Fixed the CSS background-color syntax.
- **S2** – Fixed the heading CSS selector.
- **S3** – Fixed the registration form CSS selector.
- **S4** – Fixed the CSS padding syntax.
- **S5** – Fixed the button onclick function.

### Medium Level
- **M1** – Fixed Student Name DOM ID.
- **M2** – Changed Email and Date of Birth to appropriate HTML5 input types.
- **M3** – Added required field validation for Student Name, Email and Course.
- **M4** – Fixed the result area DOM ID and `innerHTML`.
- **M5** – Fixed the registration confirmation message and logic.

### Difficult Level
- **D1** – Corrected the validation logic using `||`.
- **D2** – Added validation for empty and cancelled semester input.
- **D3** – Added expertise checkbox selection and validation.
- **D4** – Prevented unwanted form submission and page reload.
- **D5** – Corrected the complete registration flow.

## Registration Flow

The final program follows this sequence:

```text
Enter Information
        ↓
Validate Required Fields
        ↓
Get Semester
        ↓
Validate Semester
        ↓
Check Expertise
        ↓
Ask Confirmation
        ↓
Display Registration Result
        ↓
Show Success Alert
