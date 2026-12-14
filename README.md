# Office Move

Static HTML app with preconfigured Supabase authentication and exercise-history sync. No build step or environment variables are needed.

## Vercel
Import this repository, use framework preset Other, root directory `./`, leave build command and output directory at defaults, and deploy. Sign in using the private Supabase user you created. Test a completed exercise on one device, then sign in on the other and choose Sync now. Settings are device-local.

Only the public Supabase client key is embedded. Never add a password or service-role key to the repository.