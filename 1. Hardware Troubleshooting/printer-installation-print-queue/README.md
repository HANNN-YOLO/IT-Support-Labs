# Printer Installation & Print Queue Management

**Category:** Hardware Troubleshooting / Printer Support  
**Lab Environment:** Windows 11 Pro Virtual Machine  
**Virtualization:** Oracle VirtualBox  
**Printer:** Microsoft Print to PDF

## Overview

This lab focuses on basic printer management and print job verification in a Windows 11 Pro virtual environment.

The objective is to understand how to:

- Identify printers available in Windows.
- Inspect printer configuration through Printer Properties.
- Open and monitor the print queue.
- Submit a document as a print job.
- Verify the print job status and generated output.

## Lab Environment

| Component      | Configuration                                |
| -------------- | -------------------------------------------- |
| Host OS        | Windows 11                                   |
| Virtualization | Oracle VirtualBox 7.2.22                     |
| Guest OS       | Windows 11 Pro 64-bit                        |
| Printer        | Microsoft Print to PDF                       |
| Tools          | Windows Settings, File Explorer, Print Queue |
| Storage        | IT Support Labs folder on drive I:           |

## Lab Scope

This lab covers the Windows printing workflow using Microsoft Print to PDF.

It does not simulate physical printer mechanisms, including:

- Paper jams and paper feed problems.
- Rollers, cartridges, ink, or toner.
- Physical printer connectivity.
- Scanner and Automatic Document Feeder (ADF) functionality.

## Repository Structure

```text
printer-installation-print-queue-management/
├── Evidence/
│   ├── Checking the list of detected printers.png
│   ├── Checking the printer configuration.png
│   ├── Opening the print queue.png
│   └── Sending documents for testing.png
├── Result/
│   ├── Printer Installation & Print Queue Management - EN.pdf
│   ├── Printer Installation & Print Queue Management - ID.pdf
│   ├── test-print-result-EN.md
│   └── test-print-result-ID.md
├── printer-installation-print-queue.png
├── README.md
└── Readme-id.md
```

## Lab Workflow

1. Check the list of detected printers.
2. Inspect the printer configuration.
3. Open the print queue.
4. Send a document for testing.
5. Verify the print job status.
6. Confirm that the generated PDF can be opened.

## Results

The virtual print job was successfully processed using Microsoft Print to PDF.

The print queue displayed the Printed status, and the generated PDF file was successfully opened and verified.

## Documentation

## Documentation

- [English Lab Documentation (PDF)](./Result/Printer%20Installation%20%26%20Print%20Queue%20Management%20-%20EN.pdf)
- [Indonesian Lab Documentation (PDF)](./Result/Printer%20Installation%20%26%20Print%20Queue%20Management%20-%20ID.pdf)
- [English Test Result](./Result/test-print-result-EN.md)
- [Indonesian Test Result](./Result/test-print-result-ID.md)
- [Evidence Screenshots](./Evidence/)

## Learning Outcome

- Basic printer management in Windows.
- Understanding Printer Properties and Print Queue.
- Print job submission and result verification.
- Awareness of the limitations of virtual printer testing.

## Limitations

This is a virtual printing exercise. Successful completion confirms the Windows virtual printing workflow, not the functionality of a physical printer.
