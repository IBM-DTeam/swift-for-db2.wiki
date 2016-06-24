```
import Foundation
import IBMDB

let db = IBMDB()
let connString = "DRIVER={DB2};DATABASE=?;UID=?;PWD=?;HOSTNAME=?;PORT=?"

let info = db.connectSync(info: connString)

if info.error != nil {
    print(info.error)
} else {
    let conn = info.connection
    let query = "SELECT * FROM SOME_TABLE"

    let response = conn!.querySync(query: query)

    if response.error != nil {
        print(response.error)
    } else {
        print(response.result)
    }
}
```