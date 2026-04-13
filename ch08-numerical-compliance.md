# 8 Numerical Compliance

This chapter covers how Metal represents floating-point numbers regarding accuracy in
mathematical operations. Metal is compliant to a subset of the IEEE 754 standard.


### 8.1 INF, NaN, and Denormalized Numbers

INF must be supported for single-precision, half-precision, and brain floating-point numbers.
NaNs must be supported for single-precision, half-precision, and brain floating-point numbers
(with fast math disabled). If fast math is enabled the behavior of handling NaN or INF (as inputs
or outputs) is undefined. Signaling NaNs are not supported.
Denormalized single-precision, half-precision, or brain floating-point numbers passed as input
to or produced as the output of single-precision, half-precision, or brain floating-point
arithmetic operations may be flushed to zero.


### 8.2 Rounding Mode

Either round ties to even or round toward zero rounding mode may be supported for single-
precision, half-precision, and brain floating-point operations.


### 8.3 Floating-Point Exceptions

Floating-point exceptions are disabled in Metal.


### 8.4 ULPs and Relative Error

**Table 8.1 describes the minimum accuracy of single-precision floating-point basic arithmetic**

```
operations and math functions given as ULP values. The reference value used to compute the
ULP value of an arithmetic operation is the infinitely precise result.
```

**Table 8.1. Accuracy of single-precision floating-point operations and functions**

| Math function | Minimum accuracy (ULP values) |
| --- | --- |
| x + y | Correctly rounded |
| x - y | Correctly rounded |
| x * y | Correctly rounded |
| 1.0 / x | Correctly rounded |
| x / y | Correctly rounded |
| acos                  < | = 4 ulp |
| acosh                 < | = 4 ulp |
| asin                  < | = 4 ulp |
| asinh                 < | = 4 ulp |
| atan                  < | = 5 ulp |
| atan2                 < | = 6 ulp |
| atanh                 < | = 5 ulp |
| ceil                  C | orrectly rounded |
| copysign              0 | ulp |
| cos                   < | = 4 ulp |
| cosh                  < | = 4 ulp |
| cospi                 < | = 4 ulp |
| exp                   < | = 4 ulp |
| exp2                  < | = 4 ulp |
| exp10                 < | = 4 ulp |
| fabs                  0 | ulp |
| fdim                  C | orrectly rounded |
| floor                 C | orrectly rounded |
| fma                   C | orrectly rounded |
| fmax                  0 | ulp |
| fmin                  0 | ulp |
| fmod                  0 | ulp |
| fract                 C | orrectly rounded |
| frexp                 0 | ulp |
| ilogb                 0 | ulp |
| ldexp                 C | orrectly rounded |
| log                   < | = 4 ulp |
| log2                  < | = 4 ulp |
| log10 | <= 4 ulp |
| modf | 0 ulp |
| nextafte | r              0 ulp |
| pow | <= 16 ulp |
| powr | <= 16 ulp |
| rint | Correctly rounded |
| round | Correctly rounded |
| rsqrt | Correctly rounded |
| sin | <= 4 ulp |
| sincos | <= 4 ulp |
| sinh | <= 4 ulp |
| sinpi | <= 4 ulp |
| sqrt | Correctly rounded |
| tan | <= 6 ulp |
| tanpi | <= 6 ulp |
| tanh | <= 5 ulp |
| trunc | Correctly rounded |

**Table 8.2 describes the minimum accuracy of single-precision floating-point arithmetic**

```
operations given as ULP values with fast math enabled (which is the default unless you specify
-fno-fast-math as a compiler option).
```

**Table 8.2. Accuracy of single-precision operations and functions with fast math**

```
                                    enabled
 Math function          Minimum accuracy (ULP values)
 x + y                  Correctly rounded
 x - y                  Correctly rounded
 x * y                  Correctly rounded
 1.0 / x                <= 1 ulp for x in the domain of 2-126 to 2126
Math function         Minimum accuracy (ULP values)
x / y                 <= 2.5 ulp for y in the domain of 2-126 to 2126
acos(x)               <= 5 ulp for x in the domain [-1, 1]
acosh(x)              Implemented as log(x + sqrt(x * x – 1.0))
asin(x)               <= 5 ulp for x in the domain [-1, 1] and |x| >= 2-125
asinh(x)              Implemented as log(x + sqrt(x * x + 1.0))
atan(x)               <= 5 ulp
atanh(x)              Implemented as 0.5 * (log( (1.0 + x) / (1.0 – x) )
atan2(y, x)           Implemented as
                      if x > 0, atan(y / x),
                      if x < 0 and y > 0, atan(y / x) + M_PI_F
                      if x < 0 and y < 0, atan(y / x) – M_PI_F
                      and if x = 0 or y = 0, the result is undefined.
ceil                  Correctly rounded
```

copysign              0 ulp

cos(x)                For x in the domain [-pi, pi], the maximum absolute error is <= 2-13 and
larger otherwise.
cosh(x)               Implemented as 0.5 * (exp(x) + exp(-x))

cospi(x)              For x in the domain [-1, 1], the maximum absolute error is <= 2-13 and
larger otherwise.
exp(x)                <= 3 + floor(fabs(2 * x)) ulp
exp2(x)               <= 3 + floor(fabs(2 * x)) ulp

exp10(x)              Implemented as exp2(x * log2(10))
fabs                  0 ulp
fdim                  Correctly rounded

floor                 Correctly rounded
fma                   Correctly rounded
fmax                  0 ulp

fmin                  0 ulp
fmod                  Undefined

Math function         Minimum accuracy (ULP values)
fract                 Correctly rounded
frexp                 0 ulp
ilogb                 0 ulp
ldexp                 Correctly rounded

log(x)                For x in the domain [0.5, 2], the maximum absolute error is <= 2-21;
otherwise if x > 0 the maximum error is <= 3 ulp; otherwise the
results are undefined.
log2(x)               For x in the domain [0.5, 2], the maximum absolute error is <= 2-22;
otherwise if x > 0 the maximum error is <= 2 ulp; otherwise the results
are undefined.
log10(x)              Implemented as log2(x) * log10(2)
modf                  0 ulp
pow(x, y)             Implemented as exp2(y * log2(x)).
Undefined for x = 0 and y = 0.
powr(x, y)            Implemented as exp2(y * log2(x)).
Undefined for x = 0 and y = 0.
rint                  Correctly rounded
round(x)              Correctly rounded
rsqrt                 <= 2 ulp
sin(x)                For x in the domain [-pi, pi], the maximum absolute error is <= 2-13 and
larger otherwise.

sinh(x)               Implemented as 0.5 * (exp(x) – exp(-x))
sincos(x)             ULP values as defined for sin(x) and cos(x)

sinpi(x)              For x in the domain [-1, 1], the maximum absolute error is <= 2-13 and
larger otherwise.
sqrt(x)               Implemented as x * rsqrt(x) with special cases handled correctly.
tan(x)                Implemented as sin(x) * (1.0 / cos(x))
tanh(x)
Implemented as (t – 1.0)/(t + 1.0), where t = exp(2.0 *
x)

tanpi(x)              Implemented as tan(x * pi)
trunc                 Correctly rounded

**Table 8.3 describes the minimum accuracy of half-precision floating-point basic arithmetic**

```
operations and math functions given as ULP values. Table 8.3 applies to iOS and macOS,
starting with Apple GPU Family 4 hardware.
```

**Table 8.3. Accuracy of half-precision floating-point operations and functions**

| Math function | Minimum accuracy (ULP values) |
| --- | --- |
| x + y | Correctly rounded |
| x - y | Correctly rounded |
| x * y | Correctly rounded |
| 1.0 / x | Correctly rounded |
| x / y | Correctly rounded |
| acos(x) | <= 1 ulp |
| acosh(x) | <= 1 ulp |
| asin(x) | <= 1 ulp |
| asinh(x) | <= 1 ulp |
| atan(x) | <= 1 ulp |
| atanh(x) | <= 1 ulp |
| atan2(y, x) | <= 1 ulp |
| ceil | Correctly rounded |
| copysign | 0 ulp |
| cos(x) | <= 1 ulp |
| cosh(x) | <= 1 ulp |
| cospi(x) | <= 1 ulp |
| exp(x) | <= 1 ulp |
| exp2(x) | <= 1 ulp |
| exp10(x) | <= 1 ulp |
| fabs | 0 ulp |
| fdim | Correctly rounded |
| floor | Correctly rounded |
| fma | Correctly rounded |
| fmax | 0 ulp |
| fmin | 0 ulp |
| fmod | 0 ulp |
| fract | Correctly rounded |
| frexp | 0 ulp |
| ilogb | 0 ulp |
| ldexp | Correctly rounded |
| log(x) | <= 1 ulp |
| log2(x) | <= 1 ulp |
| log10(x) | <= 1 ulp |
| modf | 0 ulp |
| nextafter | 0 ulp |
| rint | Correctly rounded |
| round(x) | Correctly rounded |
| rsqrt | Correctly rounded |
| sin(x) | <= 1 ulp |
| sinh(x) | <= 1 ulp |
| sincos(x) | ULP values as defined for sin(x) and cos(x) |
| sinpi(x) | <= 1 ulp |
| sqrt(x) | Correctly rounded |
| tan(x) | <= 1 ulp |
| tanh(x) | <= 1 ulp |
| tanpi(x) | <= 1 ulp |
| trunc | Correctly rounded |

**Table 8.4 describes the minimum accuracy of brain floating-point basic arithmetic operations**

```
and math functions given as ULP values. Table 8.4 applies to all OS, starting with Apple GPU
Family 6 or Metal GPU Family 3.
```

**Table 8.4. Accuracy of brain floating-point operations and functions**

| Math function | Minimum accuracy (ULP values) |
| --- | --- |
| x + y | Correctly rounded |
| x - y | Correctly rounded |
| x * y | Correctly rounded |
| 1.0 / x | Correctly rounded |
| x / y | Correctly rounded |

**Table 8.5. Accuracy of brain floating-point operations and functions with fast**

```
                                 math enabled
  Math function          Minimum accuracy (ULP values)
  x + y                  Correctly rounded
  x - y                  Correctly rounded
  x * y                  Correctly rounded
  1.0 / x                <= 0.6 ulp for x in the domain of 2-126 to 2126
  x / y                  <= 0.6 ulp for y in the domain of 2-126 to 2126
```

Even though the precision of individual math operations and functions are specified in Table
8.1, Table 8.2, Table 8.3, Table 8.4, and Table 8.5, the Metal compiler, in fast math mode (see
section 1.6.5), may do various optimization like reassociate floating-point operations that may
dramatically change results in floating-point. Reassociation may change or ignore the sign of
zero, allow optimizations to assume the arguments and result are not NaN or +/-INF, inhibit or
create underflow or overflow and thus cannot be in code that relies on rounding behavior such
as (x + 252) - 252, or ordered floating-point comparisons.
The ULP is defined as follows:
If x is a real number that lies between two ﬁnite consecutive floating-point numbers a and b,
without being equal to one of them, then ulp(x) = |b − a|, otherwise ulp(x) is the
distance between the two nonequal ﬁnite floating-point numbers nearest x. Moreover,
ulp(NaN) is NaN.


### 8.5 Edge Case Behavior in Flush to Zero Mode

If denormalized values are flushed to zero, then a function may return one of four results:
1. Any conforming result when not in flush to zero mode.
2. If the result given by step 1 is a subnormal before rounding, it may be flushed to zero.
3. Any nonflushed conforming result for the function if one or more of its subnormal
operands are flushed to zero.
4. If the result of step 3 is a subnormal before rounding, the result may be flushed to zero.
In each of the above cases, if an operand or result is flushed to zero, the sign of the zero is
undefined.


### 8.6 Conversion Rules for Floating-Point and Integer

Types
When converting from a floating-point type to an integer, the conversion uses round toward
zero rounding mode. Use the “round ties to even” or “round toward zero” rounding mode for
conversions from a floating-point or integer type to a floating-point type.
The conversions from half and bfloat to float are lossless. Conversions from float to
half or to bfloat round the mantissa using the round ties to even rounding mode. When
converting a float to a half, denormalized numbers generated for the half data type may
not be flushed to zero.
When converting a floating-point type to an integer type, if the floating-point value is NaN, the
resulting integer is 0.
Note that fast math does not change the accuracy of conversion operations.


### 8.7 Texture Addressing and Conversion Rules

The texture coordinates specified to the sample, sample_compare, gather,
gather_compare, read, and write functions cannot be INF or NaN. An out-of-bound
texture read returns the default value for each component, as described in section 6.12, and
Metal ignores an out-of-bound texture write.
The following sections discuss the application of conversion rules when reading and writing
textures in a graphics or kernel function. When performing a multisample resolve operation,
these conversion rules do not apply.


#### 8.7.1 Conversion Rules for Normalized Integer Pixel Data Types

This section discusses converting normalized integer pixel data types to floating-point values
and vice-versa.


##### 8.7.1.1 Converting Normalized Integer Pixel Data Types to Floating-Point Values

For textures that have 8-, 10-, or 16-bit normalized unsigned integer pixel values, the texture
sample and read functions convert the pixel values from an 8- or 16-bit unsigned integer to a
normalized single- or half-precision floating-point value in the range [0.0 … 1.0].

For textures that have 8- or 16-bit normalized signed integer pixel values, the texture sample
and read functions convert the pixel values from an 8- or 16-bit signed integer to a normalized
single- or half-precision floating-point value in the range [-1.0 … 1.0].
These conversions are performed as listed in the second column of Table 8.6. The precision of
the conversion rules is guaranteed to be <= 1.5 ulp, except for the cases described in the
“Corner Cases” column.

**Table 8.6. Conversion to a normalized float value**

| Convert from | Conversion rule to normalized | Corner cases |
| --- | --- | --- |
|  | float |  |
| 1-bit normalized | float(c) | 0 must convert to 0.0 |
| unsigned integer |  | 1 must convert to 1.0 |
| 2-bit normalized | float(c) / 3.0 | 0 must convert to 0.0 |
| unsigned integer |  | 3 must convert to 1.0 |
| 4-bit normalized | float(c) / 15.0 | 0 must convert to 0.0 |
| unsigned integer |  | 15 must convert to 1.0 |
| 5-bit normalized | float(c) / 31.0 | 0 must convert to 0.0 |
| unsigned integer |  | 31 must convert to 1.0 |
| 6-bit normalized | float(c) / 63.0 | 0 must convert to 0.0 |
| unsigned integer |  | 63 must convert to 1.0 |
| 8-bit normalized | float(c) / 255.0 | 0 must convert to 0.0 |
| unsigned integer |  | 255 must convert to 1.0 |
| 10-bit normalized | float(c) / 1023.0 | 0 must convert to 0.0 |
| unsigned integer |  | 1023 must convert to 1.0 |
| 16-bit normalized | float(c) / 65535.0 | 0 must convert to 0.0 |
| unsigned integer |  | 65535 must convert to 1.0 |
| 8-bit normalized | max(-1.0, | -128 and -127 must convert to -1.0 |
| signed integer | float(c)/127.0) | 0 must convert to 0.0 127 must convert to 1.0 |
| 16-bit normalized | max(-1.0, | -32768 and -32767 must convert to |
| signed integer | float(c)/32767.0) | -1.0 0 must convert to 0.0 32767 must convert to 1.0 |


##### 8.7.1.2 Converting Floating-Point Values to Normalized Integer Pixel Data Types

For textures that have 8-, 10-, or 16-bit normalized unsigned integer pixel values, the texture
write functions convert the single- or half-precision floating-point pixel value to an 8- or 16-bit
unsigned integer.

For textures that have 8- or 16-bit normalized signed integer pixel values, the texture write
functions convert the single- or half-precision floating-point pixel value to an 8- or 16-bit
signed integer.
NaN values are converted to zero.
Conversions from floating-point values to normalized integer values are performed as listed in
**Table 8.7.**

**Table 8.7. Conversion from floating-point to a normalized integer value**

| Convert to | Conversion rule to normalized integer |
| --- | --- |
| 1-bit normalized | x = min(max(f, 0.0), 1.0) |
| unsigned integer | i0:0 = intRTNE(x) |
| 2-bit normalized | x = min(max(f * 3.0, 0.0), 3.0) |
| unsigned integer | i1:0 = intRTNE(x) |
| 4-bit normalized | x = min(max(f * 15.0, 0.0), 15.0) |
| unsigned integer | i3:0 = intRTNE(x) |
| 5-bit normalized | x = min(max(f * 31.0, 0.0), 31.0) |
| unsigned integer | i4:0 = intRTNE(x) |
| 6-bit normalized | x = min(max(f * 63.0, 0.0), 63.0) |
| unsigned integer | i5:0 = intRTNE(x) |
| 8-bit normalized | x = min(max(f * 255.0, 0.0), 255.0) |
| unsigned integer | i7:0 = intRTNE(x) |
| 10-bit normalized | x = min(max(f * 1023.0, 0.0), 1023.0) |
| unsigned integer | i9:0 = intRTNE(x) |
| 16-bit normalized | result = min(max(f * 65535.0, 0.0), 65535.0) |
| unsigned integer | i15:0 = intRTNE(x) |
| 8-bit normalized | result = min(max(f * 127.0, -127.0), 127.0) |
| signed integer | i7:0 = intRTNE(x) |
| 16-bit normalized | result = min(max(f * 32767.0, -32767.0),32767.0) |
| signed integer | i15:0 = intRTNE(x) |

In Metal 2, all conversions to and from unorm data types round correctly.


#### 8.7.2 Conversion Rules for Half-Precision Floating-Point Pixel Data Type

For textures that have half-precision floating-point pixel color values, the conversions from
half to float are lossless. Conversions from float to half round the mantissa using the
round ties to even rounding mode. Denormalized numbers for the half data type which may be
generated when converting a float to a half may not be flushed to zero. A float NaN may

be converted to an appropriate NaN or be flushed to zero in the half type. A float INF must
be converted to an appropriate INF in the half type.


#### 8.7.3 Conversion Rules for Single-Precision Floating-Point Pixel Data Type

The following rules apply for reading and writing textures that have single-precision floating-
point pixel color values:
- NaNs may be converted to a NaN value(s) or be flushed to zero.
- INFs must be preserved.
- Denormalized numbers may be flushed to zero.
- All other values must be preserved.

#### 8.7.4 Conversion Rules for 10- and 11-bit Floating-Point Pixel Data Type

The floating-point formats use 5 bits for the exponent, with 5 bits of mantissa for 10-bit
floating-point types, or 6-bits of mantissa for 11-bit floating-point types with an additional
hidden bit for both types. There is no sign bit. The 10- and 11-bit floating-point types preserve
denormalizes.
These floating-point formats use the following rules:
- If the exponent and mantissa are 0, the floating-point value is 0.0.
- If the exponent is 31 and the mantissa is != 0, the resulting floating-point value is a NaN.
- If the exponent is 31 and the mantissa is 0, the resulting floating-point value is positive
  infinity.
- If 0 <= exponent <= 31, the floating-point value is 2 ^ (exponent - 15) * (1 + mantissa/N).
- If the exponent is 0 and the mantissa is != 0, the floating-point value is a denormalized
  number given as 2 ^ (exponent – 14) * (mantissa / N). If mantissa is 5 bits, N is 32; if
  mantissa is 6 bits, N is 64.
Conversion of a 10- or 11-bit floating-point pixel data type to a half- or single-precision
floating-point value is lossless. Conversion of a half or single precision floating-point value to a
10- or 11-bit floating-point value must be <= 0.5 ULP. Any operation that results in a value less
than zero for these floating-point types is clamped to zero.

#### 8.7.5 Conversion Rules for 9-bit Floating-Point Pixel Data Type with a 5-bit

Exponent
The RGB9E5_SharedExponent shared exponent floating-point format uses 5 bits for the
exponent and 9 bits for the mantissa. There is no sign bit.
Conversion from this format to a half- or single-precision floating-point value is lossless and
computed as 2 ^ (shared exponent – 15) * (mantissa/512) for each color channel.
Conversion from a half or single precision floating-point RGB color value to this format is
performed as follows, where N is the number of mantissa bits per component (9), B is the
exponent bias (15) and Emax is the maximum allowed biased exponent value (31).
- Clamp the r, g, and b components (in the process, mapping NaN to zero) as follows:
rc = max(0, min(sharedexpmax, r)
gc = max(0, min(sharedexpmax, g)
bc = max(0, min(sharedexpmax, b)

Where sharedexpmax = ((2N – 1)/2N) * 2(Emax– B).
- Determine the largest clamped component maxc:
  maxc = max(rc, gc, bc)
- Compute a preliminary shared exponent expp:
  expp = max(-B – 1, floor(log2(maxc)) + 1 + B
- Compute a refined shared exponent exps:
  maxs = floor((maxc / 2^(expp-B-N) + 0.5f)
  exps = expp, if 0 <= maxs < 2N, and exps = expp + 1, if maxs = 2N.
- Finally, compute three integer values in the range 0 to 2N – 1:
  rs = floor(rc / 2^(exps-B-N) + 0.5f)
  gs = floor(gc / 2^(exps-B-N) + 0.5f)
  bs = floor(bc / 2^(exps-B-N) + 0.5f)
Conversion of a half- or single-precision floating-point color values to the
MTLPixelFormatRGB9E5Float shared exponent floating-point value is <= 0.5 ULP.


#### 8.7.6 Conversion Rules for Signed and Unsigned Integer Pixel Data Types

For textures that have an 8- or 16-bit signed or unsigned integer pixel values, the texture
sample and read functions return a signed or unsigned 32-bit integer pixel value. The
conversions described in this section must be correctly saturated.
Writes to these integer textures perform one of the conversions listed in Table 8.8.
**Table 8.8. Conversion between integer pixel data types**

| Convert from | To | Conversion rule |
| --- | --- | --- |
| 32-bit signed integer | 8-bit signed integer | result = convert_char_saturate(val) |
| 32-bit signed integer | 16-bit signed integer | result = convert_short_saturate(val) |
| 32-bit unsigned | 8-bit unsigned | result = |
| integer | integer | convert_uchar_saturate(val) |
| 32-bit unsigned | 16-bit unsigned | result = |
| integer | integer | convert_ushort_saturate(val) |



#### 8.7.7 Conversion Rules for sRGBA and sBGRA Textures

Conversion from sRGB space to linear space is automatically done when sampling from an
sRGB texture. The conversion from sRGB to linear RGB is performed before the filter specified
in the sampler specified when sampling the texture is applied. If the texture has an alpha
channel, the alpha data is stored in linear color space.
Conversion from linear to sRGB space is automatically done when writing to an sRGB texture. If
the texture has an alpha channel, the alpha data is stored in linear color space.
The following is the conversion rule for converting a normalized 8-bit unsigned integer from an
sRGB color value to a floating-point linear RGB color value (call it c):
if (c <= 0.04045)
```metal
       result = c / 12.92;
else
       result = powr((c + 0.055) / 1.055, 2.4);
```

The precision of the above conversion must ensure that the delta between the resulting
infinitely precise floating-point value when converting result back to an unnormalized sRGB
value but without rounding to an 8-bit unsigned integer value (call it r) and the original sRGB 8-
bit unsigned integer color value (call it rorig) is <= 0.5; for example:
fabs(r – rorig) <= 0.5

Use the following rules for converting a linear RGB floating-point color value (call it c) to a
normalized 8-bit unsigned integer sRGB value:
```metal
if (isnan(c)) c = 0.0;
if (c > 1.0)
     c = 1.0;
else if (c < 0.0)
     c = 0.0;
else if (c < 0.0031308)
     c = 12.92 * c;
else
     c = 1.055 * powr(c, 1.0/2.4) - 0.055;

// Convert to integer scale: c = c * 255.0.
// Convert to integer: c = c + 0.5.
// Drop the decimal fraction.
// Convert the remaining floating-point(integral) value
// to an integer.
The precision of the above conversion shall be:
fabs(reference result – integer result) < 1.0.
```


