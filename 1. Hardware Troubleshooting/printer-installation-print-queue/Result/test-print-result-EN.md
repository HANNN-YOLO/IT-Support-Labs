# Test Result — Printer Installation & Print Queue Management

**Lab:** Hardware Troubleshooting / Printer Support  
**Environment:** Windows 11 Pro Virtual Machine  
**Printer:** Microsoft Print to PDF  
**Virtualization:** Oracle VirtualBox

## 1. Test Objective

To verify that Windows can process a document through the virtual printing
workflow and generate a readable PDF output.

## 2. Test Procedure

1. Open Windows Settings.
2. Navigate to Bluetooth & devices → Printers & scanners.
3. Confirm that Microsoft Print to PDF is available.
4. Open Printer Properties to inspect the printer configuration.
5. Open the print queue to monitor print job activity.
6. Submit a document for testing.
7. Check the print job status.
8. Open the generated PDF file to verify the output.

## 3. Test Results

| Test Item             | Expected Result                     | Actual Result               | Status |
| --------------------- | ----------------------------------- | --------------------------- | ------ |
| Printer detection     | Microsoft Print to PDF is available | Printer detected            | Passed |
| Printer configuration | Printer Properties can be opened    | Configuration window opened | Passed |
| Print queue           | Queue can be accessed               | Print queue opened          | Passed |
| Print job processing  | Document is processed               | Job displayed as `Printed`  | Passed |
| PDF generation        | PDF file is created                 | PDF file generated          | Passed |
| Output verification   | PDF can be opened and read          | PDF opened successfully     | Passed |

## 4. Resolution

The document was successfully processed using Microsoft Print to PDF.

No printing error was encountered during this test. The print job completed,
and the generated PDF output was accessible.

## 5. Verification

The test was considered successful based on the following observations:

- Microsoft Print to PDF was available in Windows.
- Printer Properties could be accessed.
- The print queue displayed the completed print job.
- The job status showed `Printed`.
- The generated PDF file could be opened and read.

## 6. Evidence

Supporting screenshots are available in the `Evidence/` directory.

- Printer detection.
- Printer configuration.
- Print queue status.
- Document submission and output verification.

## 7. Lessons Learned

- Printer management in Windows can be performed through Settings.
- Printer Properties provides access to printer configuration.
- Print Queue is used to monitor print job status.
- A successful virtual print job confirms that the Windows virtual
  printing workflow is functioning.
- Microsoft Print to PDF does not verify physical printer mechanisms,
  paper handling, ink, toner, or scanner functionality.

## 8. Conclusion

The virtual printing test was completed successfully.

This lab demonstrates basic Windows printer management and print job
verification. Further physical printer troubleshooting requires access
to an actual printer or an appropriate hardware training environment.
