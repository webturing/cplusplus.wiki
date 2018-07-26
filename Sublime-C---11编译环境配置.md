{
"working_dir": "$file_path",
"cmd": "g++ -Wall -std=c++11 \"$file_name\" -o \"$file_base_name\"",
"file_regex": "^(..[^:]*):([0-9]+):?([0-9]+)?:? (.*)$",
"selector": "source.c",
"variants":
[
{
"name": "Run",
        "shell_cmd": "g++ -Wall -std=c++11 \"$file\" -o \"$file_base_name\" &amp;&amp; start cmd /c \"\"${file_path}/${file_base_name}\" &amp; pause\""
}
]
}