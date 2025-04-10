# JNS Metadata Service

handleTakendownAvatar(rawName?: string, tokenId?: string): Promise<void>
This function manages avatar objects stored in Cloudflare R2 (S3-compatible) by moving them between different buckets based on whether a given tokenId is listed in a takedown list.

🔧 Purpose
Used to enforce takedown actions for JNS (JFIN Name Service) avatars by relocating the avatar file between active and takedown buckets.

📦 How it Works
Check if the name is taken down using the isNameTakenDown function.

Determine the source and destination buckets depending on the takedown status and the network environment (testnet or mainnet).

Attempt to retrieve the avatar from the source bucket to ensure it exists.

Copy the avatar to the destination bucket.

Delete the avatar from the original location.

🧪 Environment Variables
IS_TESTNET: Used to toggle between testnet and mainnet buckets.

Bucket names used:

jns, jns-testnet: For active avatars.

jns-takedown, jns-takedown-testnet: For taken down avatars.

📥 Parameters
rawName: The raw name of the avatar file.

tokenId: The token ID associated with the avatar.

🌐 Dependencies
AWS SDK v3 (@aws-sdk/client-s3)

Cloudflare R2 configured as an S3-compatible endpoint.