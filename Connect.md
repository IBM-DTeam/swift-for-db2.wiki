```
import Foundation
import IBMDB

let db = IBMDB()
let connString = "DRIVER={DB2};DATABASE=?;UID=?;PWD=?;HOSTNAME=?;PORT=?"

db.connect(info: connString) { (error, connection) -> Void in
    if error != nil {
        print(error)
    } else {
        print("Connected to the database!")

        # Now we can run queries -> connection.query(...)
    }
}
```