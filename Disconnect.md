```
import Foundation
import IBMDB

let db = IBMDB()
let connString = "DRIVER={DB2};DATABASE=?;UID=?;PWD=?;HOSTNAME=?;PORT=?"

db.connect(info: connString) { (error, connection) -> Void in
    if error != nil {
        print(error)
    } else {
        connection!.disconnect() { () -> Void in
            print("Disconnected from the database!")
        }
    }
}

```