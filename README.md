# Multi-spectral-irise-recognition-
Multi spectral irise recognition 
import cv2
import numpy as np
import matplotlib.pyplot as plt
import hashlib
import base64
from cryptography.fernet import Fernet


# Step 1: Generate a Unique Encryption Key for Each Application
def generate_application_key(master_key, app_id):
    app_key = hashlib.sha256(master_key + app_id.encode()).digest()
    return base64.urlsafe_b64encode(app_key[:32])


# Step 2: Encrypt and Decrypt Templates
def encrypt_template(template, encryption_key):
    fernet = Fernet(encryption_key)
    return fernet.encrypt(template)


def decrypt_template(encrypted_template, encryption_key):
    fernet = Fernet(encryption_key)
    return fernet.decrypt(encrypted_template)


# Step 3: Hash Templates for Matching
def hash_template(template):
    return hashlib.sha256(template).hexdigest()


# Step 4: Match Templates
def match_templates(stored_hash, input_template):
    input_hash = hash_template(input_template)
    return stored_hash == input_hash


# Step 5: Process and Segment Multispectral Iris Image
def process_image(image_path):
    image = cv2.imread(image_path, cv2.IMREAD_GRAYSCALE)
    if image is None:
        raise FileNotFoundError(f"Image not found at {image_path}")

    # Preprocessing: Denoise and enhance contrast
    blurred = cv2.GaussianBlur(image, (5, 5), 0)
    enhanced = cv2.equalizeHist(blurred)

    # Segmenting the iris region using thresholding
    _, segmented = cv2.threshold(enhanced, 50, 255, cv2.THRESH_BINARY_INV)

    return image, enhanced, segmented


# Step 6: Display Results
def display_results(original, enhanced, segmented):
    plt.figure(figsize=(15, 5))

    plt.subplot(1, 3, 1)
    plt.imshow(original, cmap='gray')
    plt.title("Original Image")
    plt.axis('off')

    plt.subplot(1, 3, 2)
    plt.imshow(enhanced, cmap='gray')
    plt.title("Enhanced Image")
    plt.axis('off')

    plt.subplot(1, 3, 3)
    plt.imshow(segmented, cmap='gray')
    plt.title("Segmented Iris")
    plt.axis('off')

    plt.show()


# Step 7: Main Workflow
def main():
    # Generate a master key (done securely in real-world applications)
    master_key = Fernet.generate_key()

    # Define Application IDs
    app_id = "Multispectral_Iris_App"
    encryption_key = generate_application_key(master_key, app_id)

    # Load and process the multispectral iris image
    image_path = "/content/images.jpeg"  # Replace with your image path
    try:
        original, enhanced, segmented = process_image(image_path)
    except FileNotFoundError as e:
        print(e)
        return

    # Simulate raw iris template (for demo purposes, use segmented image bytes)
    raw_iris_template = segmented.tobytes()

    # Encrypt and hash the template
    encrypted_template = encrypt_template(raw_iris_template, encryption_key)
    hashed_template = hash_template(raw_iris_template)

    # Simulate decryption and matching
    decrypted_template = decrypt_template(encrypted_template, encryption_key)
    is_match = match_templates(hashed_template, decrypted_template)

    # Output results
    print("Stored Hashed Template:", hashed_template)
    print("Encrypted Template:", base64.b64encode(encrypted_template).decode())
    print("Decrypted Template Matches Stored Hash:" if is_match else "No Match Found")

    # Display images
    display_results(original, enhanced, segmented)


# Run the program
if __name__ == "__main__":
    main()
