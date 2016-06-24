```
import Foundation
import IBMDB

let db = IBMDB()
let connString = "DRIVER={DB2};DATABASE=?;UID=?;PWD=?;HOSTNAME=?;PORT=?"

let info = db.connectSync(info: connString)

if (info.error != nil) {
    print(error)
} else {
    info.connection!.disconnectSync()
    print("Disconnected from the database!")
}


```