# Moving an account to SD Core: sdexport and sdimport

Two BASIC programs that copy an account from **QM**, **ScarletDME** or the **original SD** into an **SD Core** account:

| Program | Runs on | Licence |
|---|---|---|
| `sdexport` | the old system (QM, ScarletDME or original SD) | public domain |
| `sdimport` | SD Core for Linux | BSD 2-Clause |

`sdexport` writes the account's files and VOC items to one text file, the *dump*. You copy the dump to the SD Core computer, and
`sdimport` loads it into an SD Core account. Compiled code is never copied: programs come across as source and are compiled again
on SD Core.

Neither program is part of SD Core. You copy them in, use them, and delete them afterwards.

---

## What is copied, and what is not

**Copied:**

- every file the account's VOC points to with an F item: its dictionary and its data, record by record, byte for byte;
- program source (it is just records of a directory file such as `BP`);
- the account's own VOC items: sentences (S), paragraphs (PA), phrases (PH), remote items (R) and X items.

**Not copied**, and each one is named in the output:

- compiled programs (files whose names end `.OUT`) and the catalogue;
- the compiled code of an I-type dictionary item. The expression is kept, and SD Core compiles it the first time it is used;
- files whose names begin with `$` (`$HOLD`, `$SAVEDLISTS` and the like) and the VOC file itself;
- a file whose pathname leads outside the account: it begins with `/`, `\` or `@` (as the system's own files do, `@QMSYS/...`),
  contains `..`, or has a drive letter. This keeps `sdexport` from copying another account's or the system's files;
- Q pointers (they point into other accounts);
- a second VOC name for a file already copied (the name that matches the file's own pathname is the one kept);
- verbs and keywords (V and K items). These belong to the old system, and SD Core has its own.

**Set aside by `sdimport`, not lost:**

- A, S and C dictionary items. SD Core does not have these types, so each one goes, under its own id, to a file named
  after its file with `.dic.invalid` added: the A, S and C items of `CUSTOMERS` go to `customers.dic.invalid`. Rewrite
  them as I-types or D-types from there;
- VOC items of a type SD Core does not run, for example PQ (PROC) and M. Each one goes, under its own name, to the file
  `voc.invalid`.

**Left out by `sdimport`, and listed by name in its report:**

- a VOC item whose name the SD Core account already has. The existing item is kept;
- a file whose name SD Core cannot use, or two files whose names are the same apart from case.

**Changed on the way:**

- file and VOC item names become lower case (`CUSTOMERS` becomes `customers`). Record ids are not changed;
- programs that use a statement SD Core does not have will not compile. The compiler names each one.

---

## Before you start

- The old account should be quiet: nobody updating it while `sdexport` runs. `sdexport` reads without locking, so a record
  changed mid-export may be copied as it was before or after the change.
- There must be room for the dump. It is a little larger than the data (bytes outside plain ASCII take six characters each).

---

## Step 1: on the old system (QM, ScarletDME or original SD)

Do this in the account you are copying, as a user who can read all of its files.

### 1.1 Put `sdexport` in a program file of the account

For example in `BP`, as the record `SDEXPORT`. On Linux, for a directory file, that means copying the file into the
account's `BP` directory:

```bash
cp sdexport /path/to/the/account/BP/SDEXPORT
```

### 1.2 Compile it

At the system prompt:

```
BASIC BP SDEXPORT
```

### 1.3 Run it

Name the dump file to write. The file must not already exist. A pathname with a space in it goes in double or single
quotes. `sdexport` then asks which files to export:

```
RUN BP SDEXPORT /tmp/myaccount.json
Enter file(s) to be exported (leave blank to continue)
    Filename: customers
    Filename: invoices
    Filename:
```

A blank answer ends the list. Only the files given are exported, with no VOC items. A name is looked up in any case; a
name that is not a file of the account (or is the VOC, a `$` file or a `.OUT` file) is said and asked for again. **Leave
the first answer blank to export the whole account**, its VOC items included.

The files can also be named after the dump file, and then nothing is asked:

```
RUN BP SDEXPORT /tmp/myaccount.json CUSTOMERS ORDERS BP
RUN BP SDEXPORT "C:\Users\Some One\myaccount.json" ALL
```

`ALL` exports the whole account without asking. **In a script or a paragraph, always give the files or `ALL`:** with
neither, `sdexport` asks, and the lines that follow in the script are taken as the answers. A phantom is never asked; it
exports the whole account.

### 1.4 Read what it printed

Each file is listed with its record count, each file left out is listed with the reason, and a summary comes last:

```
CUSTOMERS: 1204 record(s)
BP.OUT: left out, compiled programs
...
Written to /tmp/myaccount.json:
   6 file(s), 5120 record(s), 14 VOC item(s); 5 file(s) left out.
```

If it says the write failed, the dump is incomplete. `sdimport` will refuse it.

### 1.5 Remove the program

Remove it from the account if you do not want to keep it: the `BP` record `SDEXPORT` and its compiled code in `BP.OUT`.

## Step 2: move the dump to the SD Core computer

The dump is plain ASCII text, so any copy method keeps it exactly: `scp`, `sftp`, a USB stick, or the SD Core Transfer Utility.

Put it anywhere on the SD Core computer that the administrator can read, for example a folder of its own. It does not go
inside the account: `sdimport` runs in SDSYS and reads it from where it is.

The dump holds your data. Delete it once the import is checked.

## Step 3: on SD Core

The administrator does every step, signed on as SDSYS and staying in SDSYS. In SD Core, SDSYS changes another account from
SDSYS, never after a `logto`: a `logto` is for seeing the account as its users see it.

### 3.1 Make the account

If it does not exist yet:

```
create.account myaccount
```

A new account already has `bp`. The old account's `BP` records are added to it.

### 3.2 Put sdimport in SDSYS and compile it

Copy the file `sdimport` into SDSYS's `bp` (on Linux, the directory `/usr/local/sdsys/bp`), then at the SDSYS prompt:

```
basic bp sdimport
```

This is done once; the compiled program serves every import.

### 3.3 Check, then import

Name the account to receive the files, then the dump. The account is any registered account: it need not have the old
account's name. A pathname with a space in it goes in quotes.

```
run bp sdimport myaccount /srv/dumps/myaccount.json check
```

Once it has read the whole dump and found it complete, `sdimport` lists the dump's files and asks which to import:

```
The dump holds 3 file(s), and 14 VOC item(s) (choose them with the name voc):
    CUSTOMERS                      1204 record(s)
    BP                             87 record(s)
    ORDERS                         12 record(s)
Enter file(s) to be imported (leave blank to continue)
    Filename: customers
    Filename:
```

A name is matched in any case. The name `voc` chooses the dump's VOC items. **Leave the first answer blank to import
everything.** The files can also be named after the dump (and `check`), and then nothing is asked; `ALL` there means
everything. **In a script, always give the files or `ALL`.**

```
run bp sdimport myaccount /srv/dumps/myaccount.json customers invoices
run bp sdimport myaccount /srv/dumps/myaccount.json ALL
```

`check` reads the whole dump and prints what would be done, file by file, but changes nothing:

```
CUSTOMERS                      make customers, 1204 record(s)
BP                             add to bp (it exists; records there are kept), 87 record(s)
ORDERS                         make orders, 12 record(s); 2 A, S or C dictionary item(s) to go to orders.dic.invalid
VOC items: 9 to add, 3 left out because the VOC has the name, 2 of a type SD Core does not run, to go to voc.invalid.
```

If that is what you want, run it without `check`:

```
run bp sdimport myaccount /srv/dumps/myaccount.json
```

It makes the account's new files inside the account's own directory and writes their VOC entries in the account's VOC.
It ends with a count for each file (records written, records already there and kept, items moved to a `.invalid` file,
records that could not be written) and the name of its report:

```
Report: sdimport-report-myaccount-20261202-143005.txt
```

`sdimport` refuses to run anywhere but in SDSYS, refuses SDSYS itself as the account to import into, and finds the account
only through SD Core's register of accounts, never through a pathname.

### 3.4 Read the report

The report is a text file in SDSYS's directory, named for the account and the date and time of the import. It says
where the dump came from, which account received it and what was done to each file, then lists every problem by name:

- the files `sdexport` left out on the old system, and why;
- the files `sdimport` left out, and why (none of their records were copied);
- the dictionary items moved to a `.dic.invalid` file, and the VOC items moved to `voc.invalid`;
- the VOC names the account already had, whose items from the dump were **not** copied;
- the records already there and kept, whose copies in the dump were **not** written (on SD Core for Windows, ids that
  differ only in case are one record);
- anything that could not be written.

If there are no problems it says `None.` A long list shows its first 500 entries and counts the rest. A byte in an id that is
not printable ASCII is shown as `<xx>`, its value in hexadecimal. A dump that `sdimport` refuses gets a report too, saying
why. `check` writes no report.

Its last section, NEXT, lists the command that compiles each program the import wrote.

### 3.5 Compile the programs

From SDSYS, compile each program in the account with `run.in`, as the report's NEXT section lists them:

```
run.in myaccount basic bp mainprog
```

Read what the compiler reports. A program that uses something SD Core does not have has to be changed by hand. To try a
program as the account's users would run it, use `run.in myaccount debug bp mainprog` from SDSYS, or `logto myaccount` and
run it there.

### 3.6 Tidy up

Delete the dump, and the `sdimport` record from SDSYS's `bp` if you do not want to keep it. Keep the report until the
problems in it are dealt with. Delete the `.invalid` files once their items have been rewritten or are not wanted.

## Step 3 on SD Core Solo

SD Core Solo has one account, `sduser`, and no SDSYS, so everything happens in that account and the files go into it.

1. Copy `sdimport` into the account's `bp` and compile it: `basic bp sdimport`.
2. Type `admin` to unlock Solo's administrator commands.
3. Check, then import. Give no account name (or the account's own name, `sduser`):

   ```
   run bp sdimport /srv/dumps/myaccount.json check
   run bp sdimport /srv/dumps/myaccount.json
   ```

   Choosing files, `ALL`, running again a group at a time, the `.invalid` files and the report all work as above. The
   report is written in the account's directory.
4. Compile the programs with `basic`, as the report's NEXT section lists them (Solo has no `run.in`):

   ```
   basic bp mainprog
   ```

`sdimport` tells Solo from SD Core by Solo having no `logto` command.

---

## Safety

- **Nothing is changed unless the whole dump is good.** Before writing anything, `sdimport` reads the dump from start to end.
  It refuses the whole dump if it finds any of these:

    - a line that is not what `sdexport` writes;
    - a byte that is not plain ASCII (the file was changed or damaged on the way);
    - `sdexport`'s last line is missing (the export did not finish);
    - the last line's counts do not agree with what was read.

- **Nothing is overwritten.** A record, file or VOC item that already exists in the SD Core account is kept, and is counted in
  the report. So running `sdimport` again is safe: it writes only what is not there yet.
- **Nothing is silently dropped.** Every item that cannot go where it came from is either set aside in a `.invalid` file or
  named in the report.
- **Only that account is touched.** `sdimport` makes files only inside the named account's directory, found through SD
  Core's register, and writes only that account's VOC. It uses no pathname from the dump, and it adds to an existing file
  only when the account's own VOC points to it inside the account.

---

## Running it a second time

`sdimport` can be run as many times as you like with the same dump: **one file at a time, or a group of files at a time**,
into the same account or into others. Each run imports only what it is given, and because existing records are kept and
never overwritten, a run after a partial import fills in only what is missing. Each run writes its own report; its
SELECTION section says what that run was given, and the files not given are not counted as problems.

To bring across *newer* copies of records, delete the old ones in SD Core first, or import into a fresh account.

---

## The dump format

One JSON object to a line (JSON Lines), in plain ASCII. Any JSON tool can read it.

```
{"sdexport":1,"account":"MYACCOUNT","path":"/usr/qmsys/MYACCOUNT","date":"02 DEC 2026"}
{"file":"CUSTOMERS","part":"dict","kind":"dh"}
{"id":"NAME","rec":["D","1","","Name","20L","S"]}
{"file":"CUSTOMERS","part":"data","kind":"dh"}
{"id":"1001","rec":["Smith","12 High St\u00fdLeeds"]}
{"voc":"LISTCUST","rec":["S","LIST CUSTOMERS NAME"]}
{"skip":"BP.OUT","why":"compiled programs"}
{"end":"sdexport","files":1,"records":2,"voc":1,"skipped":1}
```

- **The first line** names the format (version 1), the account, its pathname and the date.
- **A `file` line** says which file and part (`dict` or `data`) the records after it belong to. `kind` is `dh` for a hashed
  file and `dir` for a directory file.
- **An `id` line** is one record: `rec` is the list of its fields.
- **A `voc` line** is one VOC item.
- **A `skip` line** names a file that was left out, and why.
- **The last line** counts what was written. Without it the export is unfinished.

**Bytes, not characters.** Every byte outside printable ASCII is written `\u00XX`, where XX is the byte in hexadecimal. One
escape is one byte, not a Unicode character. So a value mark is `\u00fd`, a subvalue mark `\u00fc`, and the byte 200 is
`\u00c8`. The field mark never appears, because a record is a list of fields. A double quote is `\"` and a backslash is `\\`.

A program that reads the dump with an ordinary JSON library gets text whose characters are all below 256. Encoding that text as
Latin-1 gives back the exact bytes.

---

## Known limits

- **Who owns the new files.** On SD Core 2.0-1 and later, `sdimport` makes files with SD Core's own routine and, at the end,
  gives every program file it wrote to the account, as SD Core's own pages do. In a user account they belong to its user;
  in a group account they are readable and writable by the group. A program whose name holds anything but letters, digits,
  dot, hyphen and underscore is stored on disk under a changed name that `sdimport` cannot see. Such a program is named in
  the report so the administrator can give it to the account by hand. On SD Core 2.0-0 the files are created by SDSYS, with
  the account directory's group.
- **SD Core 2.0-0 and programs in capitals.** SD Core 2.0-0's `run.in` takes a program name only in lower case. On 2.0-1 a
  program imported as `MAINPROG` compiles with `run.in` as it is.
- **Directory files on QM for Windows.** Whether QM on Windows leaves a carriage return at the end of each line of program
  source is not yet known. If it does, the carriage returns are copied too. The first QM-on-Windows test will tell.
- **Directory files holding binary data.** Records of a directory file are read the way the old system reads them, line ends
  becoming field marks. Text (program source, for example) comes across exactly. A binary file in a directory file (an image,
  say) may not.
- **Very large records.** Each record is one line of the dump. Records of many megabytes work but are slow.
- **Triggers, indexes and file settings** (modulus, separation and the like) are not copied. Rebuild indexes on SD Core with its
  own commands.
- **Not yet tried on QM or ScarletDME.** Tested so far: an SD Core account exported and imported into another SD Core account,
  in a private test system on SD Core for Linux 2.0-1 (112 checks), and imported on SD Core Solo for Linux (14
  checks). The checks cover:

    - every byte value, the marks, quotes and backslashes, and a 200 KB record, all coming back exactly;
    - the refusals (a dump cut short, damaged, or with wrong counts), each changing nothing and each writing a report;
    - `sdimport` run from SDSYS, naming the account, with the dump outside every account under a quoted pathname with a space;
      and refused when run elsewhere, into SDSYS, or into an account that is not registered;
    - `check` mode, and a second import that writes nothing new;
    - the `.dic.invalid` and `voc.invalid` files holding exactly the items moved there, and the report naming each problem;
    - a program compiled with the report's `run.in` line and run, an I-type compiling on first use, and an imported sentence
      and paragraph running;
    - choosing files at the prompt and on the command line, `ALL`, the name `voc`, a name the dump does not hold, and
      running `sdimport` again for one group of files at a time;
    - the Solo form: the files into the account it runs in, the report there, and `basic` in place of `run.in`.

    The SD Core for Windows team has run an earlier version on SD Core for Windows; this version is with them to run again.
    Still to be checked on real systems: `sdexport` on QM and on ScarletDME, and `sdimport` signed on as `sduser` on a real
    Solo install (the Solo test runs in the Solo home's own account, which has the same VOC).
