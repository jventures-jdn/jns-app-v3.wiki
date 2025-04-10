# JNS Metadataservice

handleTakendownAvatar(rawName?: string, tokenId?: string): Promise<void>
Handles moving JNS (JFIN Name Service) avatar objects between Cloudflare R2 buckets based on a takedown list.

🔧 Purpose

* Enforces takedown policy for JNS avatars.
* Moves avatar objects between active and takedown buckets depending on status.

🔧 How It Works

* Checks if the given tokenId is on the takedown list using isNameTakenDown.
* Selects source and destination buckets based on:

     * Takedown status.
     * Current environment (testnet or mainnet).
* 🔍 Retrieves the avatar object from the source bucket.
* 📤 Copies the avatar to the destination bucket.
* 🗑 Deletes the original avatar from the source bucket.

🧪 Environment Variables

* IS_TESTNET: Determines if the code is running in testnet mode.
* Bucket names used:
     * Active avatars: jns, jns-testnet
     * Taken down avatars: jns-takedown, jns-takedown-testnet

📥 Parameters

* rawName (optional): Raw name of the avatar file.
* tokenId (optional): Token ID associated with the avatar.

🌐 Dependencies
* @aws-sdk/client-s3: AWS SDK v3 for interacting with S3-compatible services.
* Cloudflare R2 configured via:

S3_ACCESS_KEY
S3_SECRET_ACCESS_KEY
S3_ENDPOINT
