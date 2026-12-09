Different payloads can incite various types of responses.You can use either generic fuzzing payloads or more targeted ones. Generic payloads are those we’ve discussed so far and contain symbols, null bytes, directory traversal, encoded characters, large numbers, long strings and so on. 

Targeted fuzzing payloads are aimed at provoking a response from specific technologies and types of vulnerabilities.Targeted fuzzing payload types might  include API object or variable names, cross-site scripting (XSS) payloads, directories, file extensions, HTTP request methods, JSON or XML data, SQL or No SQL commands, or commands for particular operating systems

Targeted fuzzing payloads are more useful once you know the technologies being used. If you’re sending SQL fuzzing payloads to an API that leverages only No-SQL databases, your testing won’t be as effective.

> **SecLists has a whole section dedicated to fuzzing, and its `big-list-of-naughty strings.txt `wordlist is excellent at causing useful responses**.
>  
> The fuzzdb project is another good source for fuzzing payloads 
> (https://github.com/fuzzdb-project/fuzzdb). Also, Wfuzz has many useful payloads
   (https://github.com/xmendez/wfuzz), including a great list that combines several targeted payloads in their injection directory, called `All_attack.txt`.

Additionally, you can always quickly and easily create your own generic fuzzing payload list. In a text file, combine symbols, numbers, and characters to create each payload as line-separated entries, like this:

```txt
AAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAAA
9999999999999999999999999999999999999999
~'!@#$%^&*()-_+
{}[]|\:''; '<>?,./
%00
0x00
$ne
%24ne
$gt
%24gt
|whoami
-- -
' ''
' OR 1=1-- -
'' ''''''
漢, さ, Ж, Ѫ, Ѭ, Ѧ, Ѩ, Ѯ
😀  😃  😄 😁  😆
```

Note that instead of 40 instances of A or 9, you could write payloads consisting of hundreds them. Using a small list like this as a fuzzing payload can cause all sorts of useful and interesting responses from an API.