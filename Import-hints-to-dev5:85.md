1. Run the deploy on dev5:85.
2. In `local.cfg`, set `additional.handle.prefix` for all handles from the dump.
3. On dev5:85, check the `assetstore` in the container to see if it contains fake bitstream.
4. Delete the `__temp` folder.
5. If you want, delete all logs.
6. Run: `ssh -L5435:localhost:5435 [your_name]@dev-5.pc`
7. Configure the settings: check the endpoints and the passwords for db_dspace_5 and db_utilities_5. Set ignore section (missing-icons, epersons, etc.).
8. Run the import.