# Install Windows 11 Using UTM  

**Hardware:** MacBook M4  
**Software:** UTM  
**Goal:** Create a Windows 11 virtual machine for penetration testing practice and endpoint monitoring labs.  

## Step-by-Step Installation Guide

### 1. Download Windows 11 ISO
- **Option 1 (Recommended):** Use [CrystalFetch](https://github.com/TuringSoftware/CrystalFetch)  
- **Option 2:** Official Microsoft link → [Windows 11 ARM64](https://www.microsoft.com/en-us/software-download/windows11arm64)

### 2. Create the VM in UTM
- Open UTM → Click **Create a New Virtual Machine**  
- Choose **Virtualize** → **Windows**  
- Configure **Memory** and **CPU cores**  
- Click **Browse** and select the Windows 11 ISO  
- Configure **Storage** → Click **Save**

### 3. Install Windows 11
- Select language settings
- Select keyboard layout  
- Add Product key Or Choose **"I don't have a product key"**  
- Select Operating System **Windows 11 Pro** (recommended)  
- Accept Applicable notices and license terms 
- Select partition to install Windows 11 (Create/Config Partition)

### 4. First Boot & Setup
- Choose country/region and keyboard layout  
- Create your username and password
- Add security questions -> Login
- On the first boot, UTM will automatically start the **Guest Tools Installer**

### 5. Install UTM Guest Tools
- Click **Next** → **I Agree** → **Finish**

## Screenshots
<img width="450" height="519" alt="Screenshot 2026-04-05 at 11 17 46 AM" src="https://github.com/user-attachments/assets/80332a74-ca02-46c6-a4f2-9da539c7103f" />
<img width="446" height="515" alt="Screenshot 2026-04-05 at 11 17 51 AM" src="https://github.com/user-attachments/assets/c72cf7f1-b2e9-411e-ac95-40459b16b490" />
<img width="447" height="514" alt="Screenshot 2026-04-05 at 11 18 02 AM" src="https://github.com/user-attachments/assets/2700085e-41d2-49b2-bb1f-c72e4df6dcbf" />
<img width="450" height="514" alt="Screenshot 2026-04-05 at 11 18 21 AM" src="https://github.com/user-attachments/assets/dd153656-0643-481b-a9bc-81cffcf242c4" />
<img width="449" height="513" alt="Screenshot 2026-04-05 at 11 18 32 AM" src="https://github.com/user-attachments/assets/e9ffedf6-0ae4-49b8-ac27-a69ce77049a1" />
<img width="452" height="515" alt="Screenshot 2026-04-05 at 11 18 42 AM" src="https://github.com/user-attachments/assets/817f1267-ba3d-4c2f-82b3-21b0b9ae5589" />
<img width="447" height="514" alt="Screenshot 2026-04-05 at 11 18 51 AM" src="https://github.com/user-attachments/assets/7d3ab4f8-5296-4753-bafb-f48387258258" />
<img width="799" height="637" alt="Screenshot 2026-04-05 at 11 19 02 AM" src="https://github.com/user-attachments/assets/1b1efafc-c28b-41e4-987e-d43c056b167b" />
<img width="795" height="639" alt="Screenshot 2026-04-05 at 11 19 16 AM" src="https://github.com/user-attachments/assets/307ffc56-0eae-4a87-b16a-be11694652fa" />
<img width="799" height="641" alt="Screenshot 2026-04-05 at 11 19 25 AM" src="https://github.com/user-attachments/assets/e1055e16-1e54-4215-84b7-27c487b6c285" />
<img width="799" height="639" alt="Screenshot 2026-04-05 at 11 19 39 AM" src="https://github.com/user-attachments/assets/0a6859be-c8a3-4031-a27e-339ef3548d05" />
<img width="795" height="640" alt="Screenshot 2026-04-05 at 11 19 51 AM" src="https://github.com/user-attachments/assets/ee9dad8d-14c8-4a6b-92a2-8b1cb602b67e" />
<img width="797" height="637" alt="Screenshot 2026-04-05 at 11 20 07 AM" src="https://github.com/user-attachments/assets/173d007e-1212-45ea-b612-347774223176" />
<img width="798" height="640" alt="Screenshot 2026-04-05 at 11 20 40 AM" src="https://github.com/user-attachments/assets/40537a8b-e51c-4b05-9043-937295169876" />
<img width="799" height="640" alt="Screenshot 2026-04-05 at 11 25 36 AM" src="https://github.com/user-attachments/assets/e09eae01-9af0-466b-89ae-a545786f7fad" />
<img width="798" height="638" alt="Screenshot 2026-04-05 at 11 26 21 AM" src="https://github.com/user-attachments/assets/cce54d43-9499-44c2-b79c-f41bf6dd0dc9" />
<img width="798" height="639" alt="Screenshot 2026-04-05 at 11 26 30 AM" src="https://github.com/user-attachments/assets/2450e383-9f45-473b-b46d-c43448e191cd" />
<img width="799" height="642" alt="Screenshot 2026-04-05 at 11 26 38 AM" src="https://github.com/user-attachments/assets/d599db91-a80f-4744-be61-5e9e2d6dda29" />
<img width="799" height="642" alt="Screenshot 2026-04-05 at 11 26 38 AM" src="https://github.com/user-attachments/assets/b281a47e-3fa9-4991-b13e-c7b691246d6b" />
<img width="800" height="642" alt="Screenshot 2026-04-05 at 11 30 06 AM" src="https://github.com/user-attachments/assets/20ff025e-ba5a-43a4-b018-b2196228d1ad" />
<img width="797" height="640" alt="Screenshot 2026-04-05 at 11 30 13 AM" src="https://github.com/user-attachments/assets/ebb88611-1456-4d14-8c9f-927e54c92781" />
<img width="799" height="640" alt="Screenshot 2026-04-05 at 11 31 02 AM" src="https://github.com/user-attachments/assets/1d74c454-b14b-4cb5-986c-9d10fb820b16" />
<img width="795" height="640" alt="Screenshot 2026-04-05 at 11 31 54 AM" src="https://github.com/user-attachments/assets/9b1ba30e-025c-4c02-8822-4cefc28634ed" />
<img width="802" height="641" alt="Screenshot 2026-04-05 at 11 35 09 AM" src="https://github.com/user-attachments/assets/cae05052-7d8b-405c-800b-a87b9815b4f5" />
<img width="796" height="640" alt="Screenshot 2026-04-05 at 11 35 20 AM" src="https://github.com/user-attachments/assets/35a57e65-e8d2-42c4-bde6-2d7f836643c1" />
<img width="1023" height="808" alt="Screenshot 2026-04-05 at 11 36 00 AM" src="https://github.com/user-attachments/assets/6826e510-5d06-4dfd-b2c6-aed1541d4227" />
<img width="1020" height="807" alt="Screenshot 2026-04-05 at 11 36 33 AM" src="https://github.com/user-attachments/assets/9c039f1e-4cf1-4622-bca9-c16af8ef1da0" />



## Useful for
- Creating vulnerable machine for penetration testing practice
- Building endpoint monitoring labs

This repo shows how I installed Windows 11 VM using UTM



