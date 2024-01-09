
```
class CipherUtils(
    @Value("\${credentials.cipher-key}")
    private val cipherKey: String
) {
    fun decryptCharToStr(encrypted: String): String {
        val splits = encrypted.split("$")
        var result = ""

        val secretKey = MessageDigest.getInstance(SHA_256).digest(cipherKey.toByteArray(Charsets.UTF_8))
        val secretKeySpec = SecretKeySpec(secretKey, AES)

        val cipher = Cipher.getInstance(TRANSFORMATION)

        splits.forEachIndexed { index, split ->
            if (index == 0) {
                cipher.init(Cipher.DECRYPT_MODE, secretKeySpec, IvParameterSpec(Base64.getDecoder().decode(split)))
                return@forEachIndexed
            }

            val decodedSplit = Base64.getDecoder().decode(split)
            result += String(cipher.update(decodedSplit)) + String(cipher.doFinal())
        }

        return result
    }

    fun encryptEachChar(plainText: String): String {
        val splits = plainText.split("").toTypedArray()
        println("splits = ${splits}")

        val secretKey = MessageDigest.getInstance(SHA_256).digest(cipherKey.toByteArray(Charsets.UTF_8))
        val secretKeySpec = SecretKeySpec(secretKey, AES)

        val cipher = Cipher.getInstance(TRANSFORMATION)
        cipher.init(Cipher.ENCRYPT_MODE, secretKeySpec)

        val iv = cipher.iv

        val result = StringBuilder()
        result.append(Base64.getEncoder().encodeToString(iv)).append("$")

        for (split in splits) {
            val encryptedPart = cipher.doFinal(split.toByteArray())
            result.append(Base64.getEncoder().encodeToString(encryptedPart)).append("$")
            cipher.init(Cipher.ENCRYPT_MODE, secretKeySpec, IvParameterSpec(iv))
        }

        result.deleteCharAt(result.length - 1)
        return result.toString()
    }
```

