# Arduino Markdown 
Markdown rules for Arduino code can be found as [Arduino Markdown instructions](https://chiselapp.com/user/blister75/repository/Arduino/md_rules)

Have a look into pikchr:
~~~ pikchr
oval "Start" fit; arrow; box "Hello, World!" fit; arrow; oval "Done" fit
~~~

# Markdown code | Syntax Higlighting
**Inline code:**
This is a piece of code as `nvidia-smi`

**Javascript:**
```js
var add2 = function(number) {
  return number + 2;
}
```
**Python:**
```python
a, b = 0, 1
while b < 10:
    print(b)
    a, b = a, a + b
```

Linux script (bash):
```sh
$ cp /usr/share/doc/NVIDIA_GLX-1.0/samples/nvidia-persistenced-init.tar.bz2 .
$ bunzip2 nvidia-persistenced-init.tar.bz2
```
**Json:**
```json
{
  "firstName": "John",
  "lastName": "Smith",
  "age": 25
}
```

```sh
root@lapprox:~# ls -alh /dev/nvidia*
crw-rw-rw- 1 root root 195,   0 Dec  6 11:14 /dev/nvidia0
crw-rw-rw- 1 root root 195, 255 Dec  6 11:14 /dev/nvidiactl
crw-rw-rw- 1 root root 195, 254 Dec  6 11:14 /dev/nvidia-modeset
crw-rw-rw- 1 root root 235,   0 Dec  6 11:14 /dev/nvidia-uvm
crw-rw-rw- 1 root root 235,   1 Dec  6 11:14 /dev/nvidia-uvm-tools

/dev/nvidia-caps:
total 0
drw-rw-rw-  2 root root     80 Dec  6 11:14 .
drwxr-xr-x 21 root root   4.7K Dec  6 11:14 ..
cr--------  1 root root 240, 1 Dec  6 11:14 nvidia-cap1
cr--r--r--  1 root root 240, 2 Dec  6 11:14 nvidia-cap2
```

# Tables
| Syntax      | Description | Test Text     |
| :---        |    :----:   |          ---: |
| Header      | Title       | Here's this   |
| Paragraph   | Text        | And more      |

# Task list
- [x] Write the press release
- [ ] Update the website
- [ ] Contact the media

# Headings
### Custom heading {#custom-id}
[Heading IDs](#heading-ids)