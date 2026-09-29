# Macro Creation and Delivery
## Video showing execution & metasploit session:
[Google Drive](https://drive.google.com/file/d/1_SueVU-k_EtIwfIeR9bKNyk_n2Vm8jQU/preview)
---
The macro used here is able to achive code execution by creating a http stream and downloading & executing a RAT directly from the c2 server. This attack can largely fall under T1059.005 (Command and Scripting Interpreter: Visual Basic).

Why is the "AutoOpen" macro name significant?
- The AutoOpen macro name reserved by Office to run specific macros on document open, which can allow for a seemingly innocuous document to be opened by a user to run code arbitrarily. 

What defensive measures can organizations implement to block macro-based attacks?
Biggest measure that organizations can implement is to force a restrictive trust level in Office. Policies can force office documents to only allow for predefined/signed macros, or even more restrictively, disable the usage of all macros. [Reference](https://support.microsoft.com/en-us/office/vba/enable-or-disable-macros-in-microsoft-365-files)

# Backdooring an executable



