```
import Foundation
import IBMDB

let db = IBMDB()
let connString = "DRIVER={DB2};DATABASE=?;UID=?;PWD=?;HOSTNAME=?;PORT=?"

db.connect(info: connString) { (error, connection) -> Void in
    if error != nil {
        print(error)
    } else {
        let query = "SELECT * FROM SOME_TABLE"

        connection!.query(query: query) { (result, error) -> Void in
            if error != nil {
                print(error)
            } else {
                print(result)
            }
        }
    }
}

```