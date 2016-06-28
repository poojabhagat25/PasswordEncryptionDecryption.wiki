## **AES password encryption decryption algorithm**

AES stands for Advanced Encryption Standard.     
In this project I used user's email address for generating key.

Java Code:


import java.util.Arrays;

    import javax.crypto.Cipher;
    import javax.crypto.spec.SecretKeySpec;
    import java.security.*;
    import sun.misc.*;

    public class PasswordEncoderGenerator implements PasswordEncoder {

	// static Cipher cipher;

	private static final String ALGO = "AES";

	@SuppressWarnings("restriction")
	public String encrypt(String Data, String emailId) throws Exception {
		Key key = generateKey(emailId.getBytes());
		Cipher c = Cipher.getInstance(ALGO);
		c.init(Cipher.ENCRYPT_MODE, key);
		byte[] encVal = c.doFinal(Data.getBytes());
		String encryptedValue = new BASE64Encoder().encode(encVal);
		return encryptedValue;
	}

	
	@SuppressWarnings("restriction")
	public String decrypt(String encryptedData, String emailId) throws Exception {
		Key key = generateKey(emailId.getBytes());
		Cipher c = Cipher.getInstance(ALGO);
		c.init(Cipher.DECRYPT_MODE, key);
		byte[] decordedValue = new BASE64Decoder().decodeBuffer(encryptedData);
		byte[] decValue = c.doFinal(decordedValue);
		String decryptedValue = new String(decValue);
		return decryptedValue;
	}

	private static Key generateKey(byte[] keyValue) throws Exception {
		keyValue = Arrays.copyOf(keyValue, 16);
		Key key = new SecretKeySpec(keyValue, ALGO);
		return key;
	}
    }

The secret-key used for encryption/decryption is user's email address- converted to bytes.  The encrypted string at last encoded using 'new BASE64Encoder().encode(encVal)' that gives an ascii string.  During the decryption, the ascii base64encoded string  is decoded using 'new BASE64Decoder().decodeBuffer(encryptedData)' and then decrypted using cipher.doFinal().

![](https://drive.google.com/file/d/0BzwoX5BLnZIKendzSm5UU2dUTFk/view?usp=sharing)