# Change log

Corrections and additions to the chainbot report, newest first.

- **Revision 5 (2026-12-28).** *Corrected:* revisions 1 to 4 said "I found no public report of this malware". Two researchers had posted about it on X before this report: @suyog41 and @CtrlAlt8080. My web searches did not see their posts. The summary, section 8 and the method section now credit both and say what my searches covered. *Added:* the two MD5 values from the first post, which match neither file I hold.
- **Revision 4 (2026-12-28).** *Clarified:* the trace of the download handler covers both files; the method section had said the first only. *Added:* that the build a server runs need not be the one it hands out; the `?arch=` form of the download path; the response header the handler sets.
- **Revision 3 (2026-12-28).** Corrections after a second outside review.
  - *Withdrawn:* that a control server hands new victims a copy of its own running file. The report inferred it from a call that returns the running file's path. Tracing that call shows only bot-side code uses it, to install and update itself. The server's download handler reads a bot file from the server's storage, and in the second file picks it by processor architecture.
  - *Clarified:* the summary now says why the date of the second contract owner's last transaction matters.
- **Revision 2 (2026-12-28).** Corrections after an outside review.
  - *Corrected:* the summary said the machines that attacked my honeypots got the second server's address from the download script. That was backwards. Their exploit requests carried the address; the script passes it to a newly installed bot. How those machines learned it was not observed, and the sentence is removed.
  - *Corrected:* the report said the bot accepts a configuration only if the owner's signature checks and the version number is higher, citing text that belongs to the operator's publish tool. Tracing the strings in the first file shows the bot's polling function has its own signature check, and that "version must increase" is in the publish tool. The report now cites the bot's own strings and no longer says the bot refuses an older version.
  - *Corrected:* the Known Exploited Vulnerabilities column in cves.md was produced by a faulty script and marked 60 identifiers. Checked against CISA's catalogue itself, 84 of the 269 are listed.
  - *Corrected:* both configurations list the same 306 exploit entries, not 305 in common. The two contracts hold identical code, not only the same amount.
  - *Corrected:* the table of recently published records omitted CVE-2026-155290. The count of identifiers numbered 2026 (155) was shown under "with a published record"; 151 of them have one.
  - *Corrected:* the Aeternum row credited only Unit 42. Qrator Research Lab published on it in February 2026.
  - *Corrected:* the report said both files hold the first server's address as the bootstrap control URL. The second file's bootstrap URL is the second server; the first server's address survives there only in a script fragment.
  - *Corrected:* the service and cron paths were described as coming from the first file; they are in both. Each file's two Ethereum addresses are stored side by side; the claim that one piece of code loads them is removed.
  - *Added:* that something other than the first file's 28 modules was attacking on 24 and 25 December; the unresolved question of the first server's role; why the configurations list 306 entries against the file's 301 modules; that configuration version and bot version are separate fields; that the second contract's owner has sent no transaction since 25 December; the role option and the panel's role selector; the second search for prior reports.
  - *Added:* file hashes and chain addresses in the indicators section; the names of the scan sources; a detection rule that does not depend on the name "chainbot", with a larger size limit.
- **28 December 2026, same day as publication.** Moved a crontab indicator out of a table cell, where the page showed it with stray backslashes, and completed three product names in cves.md that had been cut short.
- **Published 28 December 2026.**
