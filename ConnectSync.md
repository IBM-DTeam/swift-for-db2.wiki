```
import Foundation
import IBMDB

let db = IBMDB()
let connString = "DRIVER={DB2};DATABASE=?;UID=?;PWD=?;HOSTNAME=?;PORT=?"

let info = db.connectSync(info: connString)

if info.error != nil {
    print(error)
} else {
    print("Connected to the database!")

    let connection = info.connection
    # Now we can run queries -> connection.query(...)
}
```