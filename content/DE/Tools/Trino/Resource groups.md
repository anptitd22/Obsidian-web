### 1. Tổng quan Trino Resource Groups

- **Chức năng:** Giới hạn tài nguyên (RAM, CPU, số query đồng thời) và áp dụng cơ chế xếp hàng (queue) thay vì làm lỗi query khi thiếu tài nguyên (chỉ từ chối query khi vượt giới hạn hàng đợi `maxQueued`).
    
- **Quy tắc phân cấp:** Một resource group chỉ được chứa **sub-groups** hoặc **nhận query trực tiếp** (không đồng thời cả hai). Query chạy trong group nào sẽ tiêu thụ tài nguyên của chính group đó và toàn bộ các group cha phía trên.
    

### 2. Cấu hình Manager (`etc/resource-groups.properties`)

- **File Manager (`file`):** Đọc cấu hình từ file JSON (`resource-groups.config-file=etc/resource-groups.json`), chỉ cần đặt trên Coordinator.
    
- **Database Manager (`db`):** Đọc cấu hình từ MySQL, PostgreSQL hoặc Oracle và tự động reload mỗi 1 giây (`resource-groups.refresh-interval`). Gồm 3 bảng chính:
    
    - `resource_groups_global_properties`: Lưu các thuộc tính toàn cục (như `cpu_quota_period`).
        
    - `resource_groups`: Định nghĩa các group, khớp với cụm qua trường `environment` (`node.environment`).
        
    - `selectors`: Các luật định tuyến query, xử lý theo thứ tự `priority` giảm dần.
        

### 3. Các thuộc tính Resource Group chính

- `name` _(Bắt buộc)_: Tên group, hỗ trợ biến động như `${USER}`, `${SOURCE}`, hoặc biến trích xuất từ regex.
    
- `hardConcurrencyLimit` _(Bắt buộc)_: Số lượng query chạy đồng thời tối đa.
    
- `softConcurrencyLimit`: Ngưỡng mềm; khi vượt ngưỡng này, query mới chỉ được chạy nếu các group ngang hàng đều không đủ điều kiện hoặc cũng đã vượt ngưỡng mềm.
    
- `maxQueued` _(Bắt buộc)_: Số query xếp hàng tối đa; vượt mức này query mới sẽ bị từ chối.
    
- `softMemoryLimit` _(Bắt buộc)_: Giới hạn RAM phân tán tối đa (VD: `1GB` hoặc `10%`), vượt mức này query mới sẽ vào hàng đợi.
    
- `softCpuLimit` & `hardCpuLimit`: Giới hạn thời gian CPU sử dụng trong chu kỳ `cpuQuotaPeriod`.
    
- `schedulingPolicy`: Chính sách chọn query từ hàng đợi / chia lượt cho sub-groups:
    
    - `fair` _(Mặc định)_: Chạy theo thứ tự FIFO và chia lượt đều cho các sub-group.
        
    - `weighted_fair`: Ưu tiên sub-group có tỷ lệ query đang chạy thấp hơn so với trọng số `schedulingWeight`.
        
    - `weighted`: Chọn ngẫu nhiên theo tỷ lệ trọng số `schedulingWeight` và `query_priority`.
        
    - `query_priority`: Chạy nghiêm ngặt theo độ ưu tiên của query.
        
- `schedulingWeight`: Trọng số ưu tiên giữa các sub-group (mặc định là `1`).
    

### 4. Selector Rules (Luật định tuyến Query)

- Các điều kiện trong cùng một selector kết hợp bằng phép **AND**; hệ thống duyệt tuần tự từ trên xuống và áp dụng selector khớp đầu tiên.
    
- **Các bộ lọc:** `user`, `originalUser`, `authenticatedUser`, `userGroup`, `source` (dùng Java Regex), `queryType` (`SELECT`, `INSERT`, `DATA_DEFINITION`, `EXPLAIN`, v.v.), và `clientTags` (query phải chứa đủ toàn bộ tag được khai báo).
    
- **Cách truyền từ Client:**
    
    - **CLI:** Dùng cờ `--source` và `--client-tags`.
        
    - **JDBC:** Truyền qua thuộc tính `source` và `clientTags` trong cấu hình kết nối.
        

### 5. Ví dụ luồng định tuyến chuẩn

1. **Admin (`bob` hoặc thuộc nhóm `admin`):** Vào thẳng group `admin` (tối đa 50 query đồng thời, chạy theo `query_priority`).
    
2. **Pipeline DDL:** Source chứa `pipeline` + loại `DATA_DEFINITION` $\rightarrow$ vào `global.data_definition` (tối đa 5 query đồng thời để giải phóng nhanh).
    
3. **Pipeline thường:** Source chứa `pipeline` $\rightarrow$ chia theo từng user `global.pipeline.pipeline_${USER}` (tổng 45 query, mỗi user tối đa 5).
    
4. **BI Tools:** Source `jdbc#(?<toolname>.*)` có tag `hipri` $\rightarrow$ chia theo tool và user `global.adhoc.bi-${toolname}.${USER}` (mỗi tool 10, mỗi user 3, chia đều theo `weighted_fair`).
    
5. **Mặc định (Catch-all):** Tất cả query còn lại $\rightarrow$ `global.adhoc.other.${USER}` (mỗi user tối đa 1 query chạy đồng thời).

```
{
  "rootGroups": [
    {
      "name": "global",
      "softMemoryLimit": "80%",
      "hardConcurrencyLimit": 100,
      "maxQueued": 1000,
      "schedulingPolicy": "weighted",
      "jmxExport": true,
      "subGroups": [
        {
          "name": "data_definition",
          "softMemoryLimit": "10%",
          "hardConcurrencyLimit": 5,
          "maxQueued": 100,
          "schedulingWeight": 1
        },
        {
          "name": "adhoc",
          "softMemoryLimit": "10%",
          "hardConcurrencyLimit": 50,
          "maxQueued": 1,
          "schedulingWeight": 10,
          "subGroups": [
            {
              "name": "other",
              "softMemoryLimit": "10%",
              "hardConcurrencyLimit": 2,
              "maxQueued": 1,
              "schedulingWeight": 10,
              "schedulingPolicy": "weighted_fair",
              "subGroups": [
                {
                  "name": "${USER}",
                  "softMemoryLimit": "10%",
                  "hardConcurrencyLimit": 1,
                  "maxQueued": 100
                }
              ]
            },
            {
              "name": "bi-${toolname}",
              "softMemoryLimit": "10%",
              "hardConcurrencyLimit": 10,
              "maxQueued": 100,
              "schedulingWeight": 10,
              "schedulingPolicy": "weighted_fair",
              "subGroups": [
                {
                  "name": "${USER}",
                  "softMemoryLimit": "10%",
                  "hardConcurrencyLimit": 3,
                  "maxQueued": 10
                }
              ]
            }
          ]
        },
        {
          "name": "pipeline",
          "softMemoryLimit": "80%",
          "hardConcurrencyLimit": 45,
          "maxQueued": 100,
          "schedulingWeight": 1,
          "jmxExport": true,
          "subGroups": [
            {
              "name": "pipeline_${USER}",
              "softMemoryLimit": "50%",
              "hardConcurrencyLimit": 5,
              "maxQueued": 100
            }
          ]
        }
      ]
    },
    {
      "name": "admin",
      "softMemoryLimit": "100%",
      "hardConcurrencyLimit": 50,
      "maxQueued": 100,
      "schedulingPolicy": "query_priority",
      "jmxExport": true
    }
  ],
  "selectors": [
    {
      "user": "bob",
      "group": "admin"
    },
    {
      "originalUser": "bob",
      "group": "admin"
    },
    {
      "authenticatedUser": "bob",
      "group": "admin"
    },
    {
      "userGroup": "admin",
      "group": "admin"
    },
    {
      "source": ".*pipeline.*",
      "queryType": "DATA_DEFINITION",
      "group": "global.data_definition"
    },
    {
      "source": ".*pipeline.*",
      "group": "global.pipeline.pipeline_${USER}"
    },
    {
      "source": "jdbc#(?<toolname>.*)",
      "clientTags": ["hipri"],
      "group": "global.adhoc.bi-${toolname}.${USER}"
    },
    {
      "group": "global.adhoc.other.${USER}"
    }
  ],
  "cpuQuotaPeriod": "1h"
}
```

Đọc thêm: https://trino.io/docs/474/admin/resource-groups.html
