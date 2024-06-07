<div dir="rtl">

# گزارش پروژه درس مبانی رمزنگاری

در این پروژه یک تابع چکیده‌ساز ساخته شده است.

## توضیحات کد

### `utils.py` module

در این قسمت توابع و کلاس‌هایی پیاده‌‌سازی شده‌اند. توابع ذکر شده در پایین برای اورلود کردن اپراتورها ساخته شده‌اند.

#### 1. `add` function

</div>

```python
def add(d1:bytes, d2:bytes) -> bytes:
    if len(d1) != len(d2):
        raise ValueError('Two data must be the same size!')
    addition_modulo = 2 ** 32
    return ((int.from_bytes(d1, 'big') + int.from_bytes(d2, 'big')) % addition_modulo).to_bytes(len(d1), 'big')
```

<div dir="rtl">

در این تابع عملیات جمع انجام می‌شود. دو مقدار از نوع بایت ورودی می‌گیرد و با تبدیل کردن آن‌ها به عدد، جمع می‌کند و مود می‌گیرد.


#### 2. `xor` function

</div>

```python
def xor(d1:bytes, d2:bytes) -> bytes:
    if len(d1) != len(d2):
        raise ValueError('Two data must be the same size!')
    return (int.from_bytes(d1, 'big') ^ int.from_bytes(d2, 'big')).to_bytes(len(d1), 'big')
```

<div dir="rtl">


در این تابع عملیات 
xor 
انجام می‌شود. دو مقدار از نوع بایت ورودی می‌گیرد و با تبدیل کردن آن‌ها به عدد، 
xor 
می‌کند.

به طریق مشابه برای عملیات بیتی دو تابع `and_bit` و `or_bit` ساخته شده است.

</div>

#### 3. `right_shift` function

```python
def right_shift(d:bytes, n:int) -> bytes:
    d_int = int.from_bytes(d, 'big')
    return (d_int >> n).to_bytes(len(d), 'big')
```

<div dir="rtl">

در این تابع عملیات شیفت به راست انجام می‌شود.

#### 4. `Block` class

شی‌های ساخته شده از این کلاس نشان دهنده یک بلوک دیتا هستند. از این بلوک دیتا برای نشان دادن کلید، متن پیام و متن‌های رمز شده استفاده می‌شود.
برای این کلاس برخی از اپراتورها 
overload 
شده‌اند تا کار عملیات ریاضی بین دو بلوک ساده‌تر شود.

##### `join` method

زمانی که زیر بلوک‌های 2تایی 32 بیتی از تابع 
`round` 
خارج شوند، به کمک این متد می‌توان این 2 زیر بلوک را یکی کرد و به یک بلوک 64بیتی تبدیل کرد.

#### 5. `S_Box` class

هر شی این کلاس بیانگر یک 
S-Box 
است. 

این کلاس یک ماتریس به عنوان 
S-Box 
نگه می‌دارد. یک متد به نام 
`substitute` 
دارد که دیتایی را ورودی می‌گیرد و آن را تبدیل به یک داده 32 بیتی می‌کند.

</div>

```python
def substitute(self, data:'Block') -> 'Block':
    if len(data) != 1:
        raise ValueError('Input data to S-Box should be 1 byte')
    column = int((Block(b'\x03') & data) | ((Block(b'\x80') & data) >> 5))
    row = int((Block(b'\x7F') & data) >> 2)
    return self.matrix[row][column]
```

<div dir="rtl">

نحوه تبدیل به این صورت است که بیت 0 و 6 و 7 برای انتخاب ستون و بقیه بیت‌ها برای انتخاب سطر استفاده می‌شود.

برای جدا کردن این بیت‌ها از عملیات مسک کردن و شیفت دادن استفاده می‌کنیم.

### `algorithm.py` module

#### 3. `MyHash` class

این کلاس اصلی الگوریتم تابع چکیده‌ساز ما است. 

##### کانستراکتور

</div>

```python
def __init__(self, keys:list[int], sbox:list[S_Box]) -> None:
    if len(keys) != 32:
        raise ValueError('Keys must be 32')
    if len(sbox) != 4:
        raise ValueError('S-Boxes must be 4')
    keys = list(map(lambda x: x.to_bytes(4, 'big'), keys))
    self.keys = list(map(Block, keys))
    self.sbox = sbox
```

<div dir="rtl">

کانستراکتور کلاس کلیدها و 
S-Box 
را ورودی می‌گیرد و مقداردهی می‌کند.

##### `round` function

این تابع 64 بیت ورودی را به دو قسمت 32 بیتی راست و چپ تقسیم می‌کند و عملیات‌های لازم را انجام می‌دهد.

</div>

```python
def round(self, input_64:Block, key:Block) -> Block:
    left_32, right_32 = input_64[:4], input_64[4:]
    return Block.join(self.w(left_32 ^ key) ^ right_32, left_32)
```

<div dir="rtl">

##### `final_round` function

این تابع مشابه تابع دور است ولی از کلیدهای 30 و 31ام استفاده می‌کند.

</div>

```python
def final_round(self, input_64:Block, keys:list[Block]) -> Block:
    left_32, right_32 = input_64[:4], input_64[4:]
    return Block.join(right_32 ^ keys[31], left_32 ^ keys[30])
```

<div dir="rtl">


##### `encrypt` method

</div>

```python
def encrypt(self, plain_text:int, salt:int, work_factor:int) -> Block:
    plain_text = Block(plain_text.to_bytes(8, 'big'))
    salt = Block(salt.to_bytes(8, 'big'))
    cipher_text = plain_text
    for _ in range(2 ** work_factor):
        cipher_text = self.box(cipher_text, self.keys) ^ salt
    return cipher_text
```

<div dir="rtl">


در این متد متن پیام و 
salt 
و عدد
work factor 
ورودی گرفته می‌شود و در یک حلقه به تعداد 
`2 ** work_factor` 
بار تابع 
`box` 
فراخوانی می‌کند.

##### `box` method

</div>

```python
 def box(self, input_64:Block, keys:list[Block]) -> Block:
    for i in range(32):
        input_64 = self.round(input_64, keys[i])
    input_64 = self.final_round(input_64, keys)
    return input_64
```

<div dir="rtl">

در این متد 32 بار تابع دور اجرا می‌شود و در آخر، تابع دور نهایی اجرا می‌شود. به هر دور یک کلید 32 بیتی داده می‌شود.

##### `w` method

</div>

```python
def w(self, input_32:Block) -> Block:
    a = self.sbox[0].substitute(input_32[:1]) + self.sbox[1].substitute(input_32[1:2])
    b = self.sbox[2].substitute(input_32[2:3]) ^ a
    return self.sbox[3].substitute(input_32[3:]) + b
```

<div dir="rtl">

در این متد 32 بیت ورودی گرفته شده، به 8 بیت تقسیم می‌شود و وارد 
S-Box 
می‌شود. بعد از تبدیل شدن به داده 32 بیتی، عملیات‌های لازم انجام می‌شود.

### تست

به کمک کد زیر می‌توان کلیدها و 
S-Box 
را از فایل خواند و از تابع چکیده‌ساز استفاده کرد.

</div>

```python
keys = re.split(r',\s+', open('keys.txt').read().strip())
keys = list(map(lambda x: int(x, 16), keys))

sbox_list = re.split(r'S-box \d\s+', open('sbox.txt').read().strip())[1:]
sbox_list = list(map(lambda x: list(map(lambda y: list(map(lambda z: Block(int(z, 16).to_bytes(4, 'big')), y.strip().split())), x.strip().split('\n'))), sbox_list))
sbox_list = list(map(S_Box, sbox_list))

my_hash = MyHash(keys=keys, sbox=sbox_list)
print(my_hash.encrypt(plain_text=0x0, 
                        salt=0x701309b2b76e6e2d, 
                        work_factor=1))
```


