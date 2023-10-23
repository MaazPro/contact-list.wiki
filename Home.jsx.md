* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
* Line :
```javascript
1 import React, {useEffect, useState} from 'react';
2 import axios from 'axios'; 
3
4 function Home() {
5  const [data, setData] = useState([]);
6  const [record, setRecord] = useState([]);
7
8  useEffect(() => {
9    axios
10      .get("https://jsonplaceholder.typicode.com/users")
11      .then((res) => {
12        setData(res.data);
13      })
14      .catch((err) => console.log(err));
15  }, []);
16  const Filter = (event) => {
17    setRecord(
18     data.filter((f) => f.name.toLowerCase().includes(event.target.value))
19    );
20  };
21  return (
22    <div className="p-5 bg-light">
23     <div className="bg-white shadow border">
24        <input
25          type="text"
26          style={
27           {borderBottom: "5px solid #F39F5A",
28            width: "100%",
29            color: "purple",
30            fontWeight: "bold"
31            }
32          }
33          onChange={Filter}
34          placeholder="Search"
35        />
36
37        <table className="table table-dark">
38          <thead>
39            <tr className="bg-danger">
40              <th>ID</th>
41              <th>Name</th>
42              <th>Email</th>
43              <th>Phone</th>
44            </tr>
45          </thead>
46          <tbody>
47            {record.map((d, i) => (
48              <tr key={i}>
49                <td>{d.id}</td>
50                <td>{d.name}</td>
51                <td>{d.email}</td>
52                <td>{d.phone}</td>
53              </tr>
54            ))}
55          </tbody>
56        </table>
57      </div>
58    </div>
59  );
60 }
61
62 export default Home
```