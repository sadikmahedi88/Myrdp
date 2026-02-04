This Python script validates email addresses from a file (maillist) and checks whether they belong to:
Gmail (gmail.com)
Microsoft services:
hotmail.com
outlook.com
live.com
The script reads emails line by line and validates each address automatically.
📂 Input File (maillist)
The input file must be a text file
One email per line
Example:
Copy code

email1@gmail.com
email2@hotmail.com
email3@outlook.com
email4@live.com
▶️ How to Run the Script
Run the script by providing the path to the maillist file as an argument:
Copy code

python validator.py maillist.txt
Or with a full path:
Copy code

python validator.py /sdcard/Download/maillist.txt
⚙️ How the Script Works
Reads the email list from the provided file path
Processes each email individually
Detects the email provider (Gmail or Microsoft)
Performs validation checks
Outputs the result (VALID / INVALID)
❗ Important Notes
The file path must be correct
Emails must be one per line
Invalid or empty lines are ignored
🔗 More
If you need more information or support, join t.me/machitools.
