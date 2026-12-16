[Elliptic curve cryptography (ECC)](https://en.wikipedia.org/wiki/Elliptic-curve_cryptography) has become a hot topic with the recent [NIST report on transitioning to post-quantum cryptography](https://www.nist.gov/news-events/news/2026/10/nist-report-provides-guidelines-transition-post-quantum-cryptography).
TLS, SSH keys, passkeys, and Bitcoin all rely on ECC, but ECC is vulnerable to sufficiently powerful quantum computers.
In this blog post, I'll implement a tiny elliptic curve from scratch in 30 lines of JavaScript: no npm packages, no `node:crypto`.
I'll also describe how these curves are vulnerable to quantum computers ([Shor's Algorithm](https://en.wikipedia.org/wiki/Shor%27s_algorithm)).
The algorithms in this blog post are intentionally trivialized for learning purposes, don't rely on them to secure real data.

The Curve
---------

An elliptic curve is the set of points `(x, y)` that satisfy an equation of the form `y² = x³ + ax + b`.
I'll use `y² = x³ + 7`, because `a = 0` keeps the code short.
Here's the entire implementation:

```javascript
const p = 43; // All math is modulo `p`
const G = { x: 2, y: 12 }; // Starting point on the curve

// JavaScript's `%` can return negative numbers, this always returns 0 to p - 1
const mod = n => ((n % p) + p) % p;

// Find `i` such that `a * i` is 1 modulo p. Brute force is fine for a tiny `p`.
// This is the function that "cracks" the encryption.
function inverse(a) {
  for (let i = 1; i < p; i++) {
    if (mod(a * i) === 1) return i;
  }
}

// P + Q. Not normal addition! See "How Adding Points Works"
function add(P, Q) {
  const slope = P.x === Q.x
    ? mod(3 * P.x ** 2 * inverse(2 * P.y))
    : mod((Q.y - P.y) * inverse(Q.x - P.x));
  const x = mod(slope ** 2 - P.x - Q.x);
  const y = mod(slope * (P.x - x) - P.y);
  return { x, y };
}

// k * G. Not normal multiplication! See "How Multiplying Points Works"
function multiply(k, G) {
  if (k === 1) return G;
  const half = multiply(Math.floor(k / 2), G);
  const doubled = add(half, half);
  return k % 2 === 0 ? doubled : add(doubled, G);
}
```

Cryptography needs exact values, not floating point numbers, so ECC does all its math on integers modulo a prime number `p`.
Different use cases pick different values for `a`, `b`, and `p`:

- **P-256** is common in TLS certificates and passkeys. It uses `a = -3` and a very large `b`.
- **[Curve25519](https://en.wikipedia.org/wiki/Curve25519)** is common in SSH keys (Ed25519) and TLS key exchange (X25519). It uses a slightly different form of equation, and gets its name from `p = 2²⁵⁵ - 19`.
- **secp256k1** is what Bitcoin and Ethereum use. It has `a = 0` and `b = 7`, like the curve in this post.

In all of these curves, `p` is enormous.
For example, The `p` value for `secp256k1` is `2²⁵⁶ - 2³² - 977`.
Below is the full `p` written out, which is 256 bits in binary:

```javascript
const bitcoinP =
  115792089237316195423570985008687907853269984665640564039457584007908834671663n;

// Convert to a buffer, then print each byte in binary, 8 bytes per line
const buf = Buffer.from(bitcoinP.toString(16), 'hex');
const bytes = [...buf].map(byte => byte.toString(2).padStart(8, '0'));
console.log(buf.length * 8, 'bits');
for (let i = 0; i < bytes.length; i += 8) {
  console.log(bytes.slice(i, i + 8).join(' '));
}
```

```
256 bits
11111111 11111111 11111111 11111111 11111111 11111111 11111111 11111111
11111111 11111111 11111111 11111111 11111111 11111111 11111111 11111111
11111111 11111111 11111111 11111111 11111111 11111111 11111111 11111111
11111111 11111111 11111111 11111110 11111111 11111111 11111100 00101111
```


That's just below `2²⁵⁶`, which is why almost all of the bits are 1.

I'll use 43, a much smaller prime number to make the math easy.

With a `p` that small, you can find every point on the curve by trying them all.

```javascript
const points = [];
for (let x = 0; x < p; x++) {
  for (let y = 0; y < p; y++) {
    if (mod(y ** 2) === mod(x ** 3 + 7)) {
      points.push(`(${x}, ${y})`);
    }
  }
}
console.log(points.length, 'points:', points.join(' '));
```

This prints the entire curve:

```
30 points: (2, 12) (2, 31) (7, 7) (7, 36) (12, 12) (12, 31) (13, 21) (13, 22) (20, 3) (20, 40) (21, 18) (21, 25) (25, 18) (25, 25) (29, 12) (29, 31) (32, 3) (32, 40) (34, 3) (34, 40) (35, 21) (35, 22) (37, 7) (37, 36) (38, 21) (38, 22) (40, 18) (40, 25) (42, 7) (42, 36)
```

The first point is `G`, and you can check it by hand: `12² = 144`, `2³ + 7 = 15`, and `144 - 15 = 129 = 3 * 43`, so the two sides are equal modulo 43.
Also notice that points come in pairs with the same `x`, like `(2, 12)` and `(2, 31)`.
That's because if `y` is a solution, so is `-y`, and `-12` modulo 43 is 31.

Every curve also has a _count_, usually written as `n`: the number of points on the curve, plus one special point called the _point at infinity_.
I'll explain the point at infinity in "How Adding Points Works".
This curve has 30 points, so its count is 31.

```javascript
const n = 31; // Count: 30 points plus the point at infinity
```

You can count the points on a tiny curve by brute force, but not on a curve with a 256-bit `p`.
Instead, there are [clever algorithms for counting points](https://en.wikipedia.org/wiki/Schoof%27s_algorithm), and each curve's standard publishes `n` alongside `p`, `a`, `b`, and `G`.
For example, secp256k1's count is:

```
115792089237316195423570985008687907852837564279074904382605163141518161494337
```

What Is ECC?
------------

ECC is public key cryptography built on one fact: there's a way to "add" points on a curve where **repeated addition is easy to do, but hard to undo**.

- `G` is a starting point on the curve that everyone agrees on.
- Your _private key_ is a random whole number `k`.
- Your _public key_ is the point you get from adding up `k` copies of `G`: `G + G + ... + G`, or `k * G` for short.

In code, `k * G` is `multiply(k, G)`, so creating a key pair takes two lines.

```javascript
const k = 1 + Math.floor(Math.random() * (n - 1)); // Private key, 1 to n - 1
const publicKey = multiply(k, G);
// Example output: { k: 20, publicKey: { x: 40, y: 18 } }
console.log({ k, publicKey });
```

Going from `k` to `k * G` is fast, even if `k` is astronomically large, because you don't need to add `G` one copy at a time.
You can double instead: `G + G` is `2 * G`, adding that to itself is `4 * G`, and adding that to itself is `8 * G`.
That's 3 additions instead of 7, and the gap grows quickly: 20 doublings gets you past `1,000,000 * G`.
Real private keys are around 256 bits, so computing `k * G` takes at most 255 doublings plus 255 extra additions for values of `k` that aren't powers of 2..

Going backwards from `k * G` to `k` doesn't have a similar shortcut.
This is called the _elliptic curve discrete logarithm problem_.
On a curve this small, you can just try every `k` until one matches.

```javascript
let guess = 1;
while (multiply(guess, G).x !== publicKey.x || multiply(guess, G).y !== publicKey.y) {
  guess++;
}
console.log('Cracked k:', guess);
```

```
Cracked k: 20
```

That takes at most 30 guesses here, but a 256-bit curve has roughly 2<sup>256</sup> possible values of `k`.
Up until recently, the best known classical (non-quantum) algorithms for the elliptic curve discrete logarithm problem take about 2<sup>128</sup> steps.

Back of napkin math: a decent modern CPU can do roughly 10 trillion floating point operations per second (10 TFLOPS).
If you could hypothetically execute 10 trillion steps per second, it would still take about `2.3467749e+25` seconds, or 743 quadrillion years, to execute 2<sup>128</sup> steps.

How Adding Points Works
-----------------------

"Adding" two points doesn't mean adding their coordinates, because the result usually wouldn't be on the curve.
Instead, `add(P, Q)` implements a geometric definition:

1. Draw a line through `P` and `Q`. If `P` and `Q` are the same point, use the tangent line at that point.
2. That line hits the curve at exactly one more point.
3. Flip that point over the x-axis. The result is `P + Q`.

Here's what that looks like on `y² = x³ + 7`:

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 800 520" width="100%" role="img" aria-labelledby="ecc-curve-title ecc-curve-desc" id="ecc-curve" style="display:block;height:auto;margin:0 0 20px">
  <title id="ecc-curve-title">Adding two points on the curve y² = x³ + 7</title>
  <desc id="ecc-curve-desc">The curve y² = x³ + 7 is symmetric over the x-axis. A straight line through points P and Q hits the curve at a third point. Flipping that third point over the x-axis gives P + Q.</desc>
  <style>
    #ecc-curve text { font-family: 'IBM Plex Sans', system-ui, -apple-system, 'Segoe UI', sans-serif; font-size: 15px; fill: #121519; }
    #ecc-curve .point { font-size: 18px; font-weight: 600; }
    #ecc-curve .muted { fill: #586170; }
    #ecc-curve .axis { stroke: #c9ced6; stroke-width: 1; }
    #ecc-curve .curve { stroke: #1c5d6e; stroke-width: 2.5; fill: none; stroke-linejoin: round; }
    #ecc-curve .line { stroke: #121519; stroke-width: 1.5; }
    #ecc-curve .flip { stroke: #586170; stroke-width: 1.5; stroke-dasharray: 5 4; }
  </style>
  <rect x="0.5" y="0.5" width="799" height="519" rx="8" fill="#ffffff" stroke="#e2e5ea"/>
  <line class="axis" x1="40" y1="260.0" x2="740" y2="260.0"/>
  <line class="axis" x1="330.0" y1="24" x2="330.0" y2="496"/>
  <text class="muted" x="750" y="265">x</text>
  <text class="muted" x="338" y="34">y</text>
  <path class="curve" d="M676.5,24.1 L653.9,42.9 L631.8,60.4 L610.2,76.4 L589.1,91.1 L568.4,104.3 L548.2,116.1 L528.5,126.5 L509.3,135.4 L490.5,143.0 L472.2,149.1 L454.4,154.0 L437.0,157.8 L420.2,160.5 L403.8,162.4 L387.9,163.6 L372.4,164.3 L357.4,164.6 L343.0,164.7 L328.9,164.8 L315.4,164.8 L302.3,164.9 L289.7,165.1 L277.6,165.6 L266.0,166.3 L254.8,167.3 L244.1,168.6 L233.9,170.1 L224.2,172.0 L214.9,174.2 L206.1,176.7 L197.8,179.5 L190.0,182.6 L182.6,185.9 L175.7,189.6 L169.3,193.5 L163.4,197.6 L157.9,202.0 L152.9,206.6 L148.4,211.4 L144.3,216.3 L140.8,221.4 L137.7,226.7 L135.1,232.1 L132.9,237.5 L131.3,243.1 L130.1,248.7 L129.4,254.3 L129.1,260.0 L129.4,265.7 L130.1,271.3 L131.3,276.9 L132.9,282.5 L135.1,287.9 L137.7,293.3 L140.8,298.6 L144.3,303.7 L148.4,308.6 L152.9,313.4 L157.9,318.0 L163.4,322.4 L169.3,326.5 L175.7,330.4 L182.6,334.1 L190.0,337.4 L197.8,340.5 L206.1,343.3 L214.9,345.8 L224.2,348.0 L233.9,349.9 L244.1,351.4 L254.8,352.7 L266.0,353.7 L277.6,354.4 L289.7,354.9 L302.3,355.1 L315.4,355.2 L328.9,355.2 L343.0,355.3 L357.4,355.4 L372.4,355.7 L387.9,356.4 L403.8,357.6 L420.2,359.5 L437.0,362.2 L454.4,366.0 L472.2,370.9 L490.5,377.0 L509.3,384.6 L528.5,393.5 L548.2,403.9 L568.4,415.7 L589.1,428.9 L610.2,443.6 L631.8,459.6 L653.9,477.1 L676.5,495.9"/>
  <line class="line" x1="57.0" y1="235.7" x2="681.8" y2="52.7"/>
  <line class="flip" x1="616.6" y1="71.8" x2="616.6" y2="448.2"/>
  <circle cx="151.5" cy="208.0" r="6" fill="#121519" stroke="#ffffff" stroke-width="2"/>
  <circle cx="298.5" cy="164.9" r="6" fill="#121519" stroke="#ffffff" stroke-width="2"/>
  <circle cx="616.6" cy="71.8" r="6" fill="#586170" stroke="#ffffff" stroke-width="2"/>
  <circle cx="616.6" cy="448.2" r="6" fill="#1c5d6e" stroke="#ffffff" stroke-width="2"/>
  <text class="point" x="141.5" y="196" text-anchor="end">P</text>
  <text class="point" x="290.5" y="151.9" text-anchor="end">Q</text>
  <text class="muted" x="630.6" y="91.8">Third point</text>
  <text class="muted" x="626.6" y="202.4">Flip over x-axis</text>
  <text class="point" x="630.6" y="444.2">P + Q</text>
  <text x="345" y="400">y² = x³ + 7</text>
</svg>

This drawing uses ordinary decimal numbers, because that's where you can see the curve.
Modulo 43 the curve is just 30 scattered dots, but the same formulas still work.

Here's how `add()` maps to those steps:

- `slope` is the slope of the line. If `P` and `Q` are different points, you can use the slope formula. If they're the same point, it's calculus: the derivative of `y² = x³ + 7` is `3x² / 2y`.
- `x` is the x coordinate of the third point, which comes from substituting the line into the curve's equation.
- `y` is the y coordinate of the third point, already flipped over the x-axis.

The only twist is division.
There are no fractions in modular arithmetic, so instead of dividing by `a`, you multiply by the _inverse_ of `a`: the number `i` where `a * i` is 1 modulo `p`.
That's what `inverse()` is for.

This code skips one edge case.
If you add `(2, 12)` and `(2, 31)`, the line is vertical and never hits the curve a third time.
[The result is a special "zero" point called the _point at infinity_](https://crypto.stanford.edu/pbc/notes/elliptic/group.html).
This post never adds such a pair, so I left it out to keep `add()` short.

How Multiplying Points Works
----------------------------

`multiply(k, G)` is the doubling approach written as a recursive function: compute half of `k * G`, add that half to itself, and add one more `G` if `k` is odd.
For example, `multiply(30, G)` computes `G`, `3 * G`, `7 * G`, `15 * G`, and finally `30 * G`.
That's 7 calls to `add()`, versus 29 if you added `G` one copy at a time.

Because the curve is so small, you can print `k * G` for every possible `k`.

```javascript
for (let k = 1; k < n; k++) {
  const { x, y } = multiply(k, G);
  console.log(`${k} * G = (${x}, ${y})`);
}
```

Here are the first few lines of output:

```
1 * G = (2, 12)
2 * G = (7, 7)
3 * G = (35, 21)
4 * G = (21, 18)
5 * G = (12, 12)
6 * G = (29, 31)
7 * G = (25, 18)
8 * G = (32, 40)
```

The points jump around with no obvious pattern, even though each one is just the previous one plus `G`.
That's why multiplication is hard to undo: looking at `(32, 40)` doesn't tell you that it's `8 * G`, or even whether it comes before or after `(25, 18)`.

The 30 multiples of `G` also cover all 30 points on the curve exactly once.
After that, `n * G` (`31 * G`) is the point at infinity and the cycle starts over, which is why the private key `k` is between 1 and `n - 1`.

Breaking ECC With a Quantum Computer
-------------------------------------------

[Shor's Algorithm](https://arxiv.org/abs/quant-ph/9508027) is best known for factoring large numbers efficiently on a quantum computer, which breaks RSA.
Factoring doesn't directly help with the elliptic curve discrete logarithm problem.
But the quantum part of Shor's Algorithm doesn't actually factor anything: it finds the _period_ of a function, meaning how far you can shift the inputs before the outputs repeat.
Factoring is one problem you can solve by finding a period.
You can also get `k` from `k * G`.

So let's presume you can find periods efficiently.
To break ECC, you need a function whose period gives away `k`.
Here's one that only uses public information: `G` and someone else's public key.

```javascript
const secretK = 20; // Pretend you don't know this
const targetKey = multiply(secretK, G);
const f = (a, b) => add(multiply(a, G), multiply(b, targetKey));

console.log(f(5, 3));
console.log(f(5 + secretK, 2));
console.log(f(5 + 2 * secretK, 1));
```

All three print the same point:

```
{ x: 35, y: 21 }
{ x: 35, y: 21 }
{ x: 35, y: 21 }
```

Every time `a` goes up by `secretK` and `b` goes down by 1, you add `secretK` copies of `G` and remove one copy of `targetKey`.
But `targetKey` is `secretK` copies of `G`, so the two changes cancel out.
In other words, the period of `f()` is the private key.

So if you had a black box `shor()` that finds periods, breaking ECC would take just a few lines.
There's one wrinkle: Shor's Algorithm doesn't output the period directly.
It outputs a random pair of numbers `c` and `d` with one guarantee: `c * a + d * b` modulo `n` is the same for any two inputs `a`, `b` where `f()` gives the same output.
In other words, the _frequency_ of the function.

That guarantee is enough to find `k`.
For example, `f(5, 3)` and `f(25, 2)` give the same output, so `5c + 3d` must equal `25c + 2d`.
That simplifies to `d = 20c`, and 20 is the private key.
In general, `d` is `c * k` modulo `n`, so dividing `d` by `c` modulo `n` gives you `k`.
If you get `c = 0`, you can't divide, so you run the algorithm again.

Why modulo `n` rather than `p`?
`p` is for the `x` and `y` coordinates of points.
But `a`, `b`, and `k` count copies of `G`, and copies of `G` wrap around at `n`: `n * G` is the point at infinity, so `(n + 1) * G` is just `G` again.

The `shor()` below is a classical stand-in: it uses brute force to find the period, which is only possible because this curve is tiny, and then returns a random `c` and `d` like the real algorithm would.

```javascript
// Black box: returns a random pair `c`, `d` where `d` is `c * r` modulo n,
// and `r` is the period: `f(a + r, b - 1)` equals `f(a, b)`.
// This is a classical algorithm, not a real implementation of Shor - treat
// this as an "oracle" for quantum Shor's algorithm.
function shor(f) {
  for (let r = 1; r < n; r++) {
    if (JSON.stringify(f(5 + r, 2)) === JSON.stringify(f(5, 3))) {
      const c = 1 + Math.floor(Math.random() * (n - 1));
      return { c, d: (c * r) % n };
    }
  }
}

const { c, d } = shor(f);
console.log({ c, d });

// `base` to the power of `e` modulo n, using the same doubling trick as `multiply()`
function power(base, e) {
  if (e === 1) return base;
  const half = power(base, Math.floor(e / 2));
  const squared = (half * half) % n;
  return e % 2 === 0 ? squared : (squared * base) % n;
}

// Divide `d` by `c` modulo n. `c` to the power of `n - 2` is the inverse of `c`.
// See Fermat's little theorem: https://en.wikipedia.org/wiki/Fermat%27s_little_theorem
const recoveredK = (d * power(c, n - 2)) % n;
console.log('Recovered k:', recoveredK);
```

I got the following output. Your `c` and `d` will likely be different, because `c` is random, but you'll always recover the same `k`.

```
{ c: 2, d: 9 }
Recovered k: 20
```

Notice that `shor()` never looks at `secretK`, only at `f()`, which anyone can compute from public information.
To divide `d` by `c` modulo `n`, you multiply `d` by the _inverse_ of `c`: the number you multiply `c` by to get 1 modulo `n`.
Because `n` is prime, the inverse of `c` is `c` to the power of `n - 2` modulo `n` ([Fermat's little theorem](https://en.wikipedia.org/wiki/Fermat%27s_little_theorem)).
In the above output, 2<sup>29</sup> modulo 31 is 16.
So `k` is `9 * 16 = 144`, which is 20 modulo 31.

`power()` computes `c` to the power of `n - 2` with the same doubling trick that `multiply()` uses: square instead of double, and multiply by `c` instead of adding `G`.
That takes at most 2 multiplications per bit of `n`, so about 500 multiplications for a 256-bit `n`.
Trying every `k` until `c * k` is `d` modulo `n` would take up to `n` steps instead, which is about 2<sup>256</sup> for a 256-bit `n`.

In other words, solving for `k` takes as many steps as in the number of bits in `n` (polynomial time).

On a classical computer, searching for the period doesn't help because searching for the period is not easier than searching for `k`.
However, presuming a quantum computer which can run `shor()` in polynomial time, you can do the rest of the work to crack ECC in polynomial time on a non-quantum computer.

That's also why switching to a bigger curve isn't a long term fix.
Post-quantum algorithms like [ML-KEM](https://csrc.nist.gov/pubs/fips/203/final) instead rely on different math problems, where there's no known period to find.

Moving On
---------

ECC sounds intimidating, but the fundamentals are just basic math.
A private key is a number, and a public key is a pair of points `x, y`.

The curves that secure real data work the same way, just with a much larger `p`.
Real implementations also need to handle big integers, the point at infinity, and [timing attacks](https://en.wikipedia.org/wiki/Timing_attack), so stick to [Node's built-in `crypto` module](https://nodejs.org/api/crypto.html) for production code.
