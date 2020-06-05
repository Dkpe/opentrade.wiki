Resolve to some initial database issues

Accountserver not loading /Server not loading / databaseServer not loading


Check all constants.js - Make sure that the sql database is pointing to correct location 
const DATABASE_PATH = **'/root/**opentrade/accountsserver/database/sqlite_accounts.db';

