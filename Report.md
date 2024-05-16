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

در این تابع عملیات جمع 