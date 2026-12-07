# Verifying callbacks in other languages

Each function checks the signature of a callback, using your callback secret.
The scheme is the same everywhere: `hex( HMAC-SHA256( secret, "<X-Gateway-Timestamp>.<raw body>" ) )`, compared in constant time with `X-Gateway-Signature`, and rejected if the timestamp is more than 300 seconds old. Always hash the **raw** body bytes.

> The Go and Ruby versions were run and checked against a known-good signature. The Java and C# versions follow the same specification but have not been run, so test them in your environment before relying on them.

## Go

```go
func verify(raw []byte, ts, sig, secret string) bool {
	t, err := strconv.ParseInt(ts, 10, 64)
	if err != nil || math.Abs(float64(time.Now().Unix()-t)) > 300 {
		return false
	}
	mac := hmac.New(sha256.New, []byte(secret))
	mac.Write([]byte(ts + "."))
	mac.Write(raw)
	got, err := hex.DecodeString(sig)
	return err == nil && hmac.Equal(mac.Sum(nil), got)
}
```

## Ruby

```ruby
require "openssl"

def valid?(raw, ts, sig, secret)
  return false unless ts =~ /\A\d+\z/ && (Time.now.to_i - ts.to_i).abs <= 300
  expected = OpenSSL::HMAC.hexdigest("SHA256", secret, "#{ts}.#{raw}")
  OpenSSL.fixed_length_secure_compare(expected, sig) rescue false
end
```

## Java

```java
static boolean valid(byte[] raw, String ts, String sig, String secret) throws Exception {
    long t = Long.parseLong(ts);
    if (Math.abs(System.currentTimeMillis() / 1000 - t) > 300) return false;
    Mac mac = Mac.getInstance("HmacSHA256");
    mac.init(new SecretKeySpec(secret.getBytes(UTF_8), "HmacSHA256"));
    mac.update((ts + ".").getBytes(UTF_8));
    byte[] expected = mac.doFinal(raw);
    return MessageDigest.isEqual(HexFormat.of().formatHex(expected).getBytes(UTF_8), sig.getBytes(UTF_8));
}
```

## C# (.NET)

```csharp
static bool Valid(byte[] raw, string ts, string sig, string secret)
{
    if (!long.TryParse(ts, out var t) || Math.Abs(DateTimeOffset.UtcNow.ToUnixTimeSeconds() - t) > 300) return false;
    using var h = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
    var expected = Convert.ToHexString(h.ComputeHash(Encoding.UTF8.GetBytes(ts + ".").Concat(raw).ToArray())).ToLowerInvariant();
    return CryptographicOperations.FixedTimeEquals(Encoding.UTF8.GetBytes(expected), Encoding.UTF8.GetBytes(sig));
}
```

## Mobile and desktop apps

Never put your API key in a mobile or desktop app. Call the API from your own backend, and have the app talk to your backend.
