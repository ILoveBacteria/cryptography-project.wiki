<div dir="rtl">

# گزارش پروژه درس مبانی رمزنگاری

در این پروژه یک الگوریتم رمزنگاری بلوکی ساخته شده است.

## توضیحات کد

### `utils.py` module

#### 1. `add` function

</div>

```python
def add(d1:bytes, d2:bytes) -> bytes:
    if len(d1) != len(d2):
        raise ValueError('Two data must be the same size!')
    addition_modulo = 2 ** (len(d1) * 8)
    return ((int.from_bytes(d1, 'big') + int.from_bytes(d2, 'big')) % addition_modulo).to_bytes(len(d1), 'big')
```

<div dir="rtl">

در این تابع عملیات جمع انجام می‌شود. دو مقدار از نوع بایت ورودی می‌گیرد و با تبدیل کردن آن‌ها به عدد، جمع می‌کند و مود می‌گیرد. اگر ورودی 16 بیتی باشد، به 2 به توان 16 مود می‌گیرد.

#### 2. `multiple` function

</div>

```python
def multiple(d1:bytes, d2:bytes) -> bytes:
    if len(d1) != len(d2):
        raise ValueError('Two data must be the same size!')
    multiple_modulo = 2 ** (len(d1) * 8) + 1
    return ((int.from_bytes(d1, 'big') * int.from_bytes(d2, 'big')) % multiple_modulo).to_bytes(len(d1), 'big')
```

<div dir="rtl">

در این تابع عملیات ضرب انجام می‌شود. دو مقدار از نوع بایت ورودی می‌گیرد و با تبدیل کردن آن‌ها به عدد، ضرب می‌کند و مود می‌گیرد. اگر ورودی 16 بیتی باشد، به `1 + 16^2` مود می‌گیرد.

#### 3. `xor` function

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

#### 4. `circular_left_shift` function

```python
def circular_left_shift(d:bytes, n:int) -> bytes:
    d_int = int.from_bytes(d, 'big')
    return (((d_int << n) % (2 ** (len(d) * 8))) | (d_int >> (len(d) * 8 - n))).to_bytes(len(d), 'big')
```

در این تابع عملیات شیفت چرخشی به چپ انجام می‌شود. ابتدا خود عدد به شیفت داده می‌شود و مود آن گرفته می‌شود تا از حداکثر محدوده سایز بیت مجاز عبور نکند. سپس با بیت‌هایی که از سمت چپ از دست رفته‌اند
 در سمت راست 
or 
می‌شود تا به صورت چرخشی بیت‌ها در سمت راست قرار گیرند.

#### 5. `Block` class

شی‌های ساخته شده از این کلاس نشان دهنده یک بلوک دیتا هستند. از این بلوک دیتا برای نشان دادن کلید، متن پیام و متن‌های رمز شده استفاده می‌شود.
برای این کلاس برخی از اپراتورها 
overload 
شده‌اند تا کار عملیات ریاضی بین دو بلوک ساده‌تر شود.

##### `break_into_sub_blocks` method

کاربرد این متد در تقسیم کردن یک بلوک به چند زیر بلوک است. مثلا زمانی که می‌خواهیم بلوک متن پیام را وارد تابع 
`round` 
بکنیم باید به 4 زیر بلوک 16 بیتی تقسیم کنیم. که به کمک این متد می‌توانیم این کار را انجام دهیم.

##### `join` method

زمانی که زیر بلوک‌های 4تایی 16 بیتی از تابع 
`round` 
خارج شوند، به کمک این متد می‌توان این 4 زیر بلوک را یکی کرد و به یک بلوک 64بیتی تبدیل کرد.

### `algorithm.py` module

#### 1. `round` function

این تابع 4 زیر بلوک 16بیتی و 6 زیرکلید 16بیتی ورودی می‌گیرد و عملیات‌های لازم را انجام می‌دهد. در نهایت 4 بلوک 16بیتی خروجی می‌دهد. 
در این تابع اپراتورهای ریاضی بین دو شی 
`Block`
اورلود شده‌اند.

#### 2. `final_round` function

این تابع 4 زیر بلوک 16بیتی و 4 زیرکلید 16بیتی ورودی می‌گیرد و عملیات‌های لازم را انجام می‌دهد.

#### 3. `MMA` class

این کلاس اصلی الگوریتم رمزنگاری ما است. 

##### کانستراکتور

</div>

```python
def __init__(self, plain_text:bytes, key:bytes) -> None:
        if len(key) != 16:
            raise ValueError('Key must be 16 bytes long')
        if (w := len(plain_text) % 8) != 0:
            zero_padding = bytearray(8 - w)
            plain_text += zero_padding
        self.plain_text = Block(plain_text)
        self.key = Block(key)
        self.sub_keys = self.generate_sub_keys(Block(key))
```

<div dir="rtl">

1. کانستراکتور این کلاس متن پیام و کلید را به صورت بایت ورودی می‌گیرد. 
2. ابتدا مطمئن می‌شود که کلید 128بیتی باشد و سپس ادامه می‌دهد.
3. چون ما با بلوک‌های 64بیتی سر و کار داریم، اگر سایز متن پیام داده شده، مضربی از 64بیت (8بایت) نبود، به آخر آن بیت `0` اضافه می‌کند تا سایز متن مضربی از 8بایت شود.
4. در آخر 52 زیرکلید‌ را به کمک متد دیگری تولید می‌کند

##### `generate_sub_keys` method

</div>

```python
def generate_sub_keys(self, key:Block) -> list[Block]:
        sub_keys = []
        while len(sub_keys) < 52:
            sub_keys.extend(list(key.break_into_sub_blocks(2)))
            key <<= 25
        return sub_keys[:52]
```

<div dir="rtl">

در این متد 52 زیرکلید ساخته می‌شود. در یک حلقه هر بار کلید را به زیر بلوک‌های 2بایتی = 16بیتی تقسیم می‌کند و 25بار به سمت چپ شیفت می‌دهد.
تا زمانی که لیست زیرکلید کامل نشده باشد این کار را انجام می‌دهد.

##### `_encrypt_block` method

</div>

```python
 def _encrypt_block(self, block_64:Block) -> Block:
        sub_block_16 = tuple(block_64.break_into_sub_blocks(2))
        for i in range(8):
            sub_block_16 = round(sub_block_16, self.sub_keys[i * 6:i * 6 + 6])
        return Block.join(final_round(sub_block_16, self.sub_keys[48:]))
```