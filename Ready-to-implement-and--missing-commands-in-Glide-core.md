### Server Commands - Missing Implementation

| Command | ID | Missing? | Protobuf Enum | RequestType Enum | Implementation | Notes |
|---------|-----|----------|---------------|------------------|----------------|-------|
| **ACL Commands** |
| `acl_cat` | 1101 | ❌ Yes | ✅ `AclCat` | ✅ `ACL_CAT` | ❌ Missing | Ready to implement |
| `acl_del_user` | 1102 | ❌ Yes | ✅ `AclDelUser` | ✅ `ACL_DEL_USER` | ❌ Missing | Ready to implement |
| `acl_dry_run` | 1103 | ❌ Yes | ✅ `AclDryRun` | ✅ `ACL_DRY_RUN` | ❌ Missing | Ready to implement |
| `acl_gen_pass` | 1104 | ❌ Yes | ✅ `AclGenPass` | ✅ `ACL_GEN_PASS` | ❌ Missing | Ready to implement |
| `acl_get_user` | 1105 | ❌ Yes | ✅ `AclGetUser` | ✅ `ACL_GET_USER` | ❌ Missing | Ready to implement |
| `acl_list` | 1106 | ❌ Yes | ✅ `AclList` | ✅ `ACL_LIST` | ❌ Missing | Ready to implement |
| `acl_load` | 1107 | ❌ Yes | ✅ `AclLoad` | ✅ `ACL_LOAD` | ❌ Missing | Ready to implement |
| `acl_log` | 1108 | ❌ Yes | ✅ `AclLog` | ✅ `ACL_LOG` | ❌ Missing | Ready to implement |
| `acl_save` | 1109 | ❌ Yes | ✅ `AclSave` | ✅ `ACL_SAVE` | ❌ Missing | Ready to implement |
| `acl_set_user` | 1110 | ❌ Yes | ⚠️ `AclSetSser` (typo) | ✅ `ACL_SET_USER` | ❌ Missing | Ready to implement (protobuf has typo) |
| `acl_users` | 1111 | ❌ Yes | ✅ `AclUsers` | ✅ `ACL_USERS` | ❌ Missing | Ready to implement |
| `acl_whoami` | 1112 | ❌ Yes | ✅ `AclWhoami` | ✅ `ACL_WHOAMI` | ❌ Missing | Ready to implement |
| **COMMAND Commands** |
| `command` | 1115 | ❌ Yes | ✅ `Command_` | ✅ `COMMAND_` | ❌ Missing | Ready to implement |
| `command_count` | 1116 | ❌ Yes | ✅ `CommandCount` | ✅ `COMMAND_COUNT` | ❌ Missing | Ready to implement |
| `command_docs` | 1117 | ❌ Yes | ✅ `CommandDocs` | ✅ `COMMAND_DOCS` | ❌ Missing | Ready to implement |
| `command_get_keys` | 1118 | ❌ Yes | ✅ `CommandGetKeys` | ✅ `COMMAND_GET_KEYS` | ❌ Missing | Ready to implement |
| `command_get_keys_and_flags` | 1119 | ❌ Yes | ✅ `CommandGetKeysAndFlags` | ✅ `COMMAND_GET_KEYS_AND_FLAGS` | ❌ Missing | Ready to implement |
| `command_info` | 1120 | ❌ Yes | ✅ `CommandInfo` | ✅ `COMMAND_INFO` | ❌ Missing | Ready to implement |
| `command_list` | 1121 | ❌ Yes | ✅ `CommandList` | ✅ `COMMAND_LIST` | ❌ Missing | Ready to implement |
| **LATENCY Commands** |
| `latency_doctor` | 1132 | ❌ Yes | ✅ `LatencyDoctor` | ✅ `LATENCY_DOCTOR` | ❌ Missing | Ready to implement |
| `latency_graph` | 1133 | ❌ Yes | ✅ `LatencyGraph` | ✅ `LATENCY_GRAPH` | ❌ Missing | Ready to implement |
| `latency_histogram` | 1134 | ❌ Yes | ✅ `LatencyHistogram` | ✅ `LATENCY_HISTOGRAM` | ❌ Missing | Ready to implement |
| `latency_history` | 1135 | ❌ Yes | ✅ `LatencyHistory` | ✅ `LATENCY_HISTORY` | ❌ Missing | Ready to implement |
| `latency_latest` | 1136 | ❌ Yes | ✅ `LatencyLatest` | ✅ `LATENCY_LATEST` | ❌ Missing | Ready to implement |
| `latency_reset` | 1137 | ❌ Yes | ✅ `LatencyReset` | ✅ `LATENCY_RESET` | ❌ Missing | Ready to implement |
| **MEMORY Commands** |
| `memory_doctor` | 1139 | ❌ Yes | ✅ `MemoryDoctor` | ✅ `MEMORY_DOCTOR` | ❌ Missing | Ready to implement |
| `memory_malloc_stats` | 1140 | ❌ Yes | ✅ `MemoryMallocStats` | ✅ `MEMORY_MALLOC_STATS` | ❌ Missing | Ready to implement |
| `memory_purge` | 1141 | ❌ Yes | ✅ `MemoryPurge` | ✅ `MEMORY_PURGE` | ❌ Missing | Ready to implement |
| `memory_stats` | 1142 | ❌ Yes | ✅ `MemoryStats` | ✅ `MEMORY_STATS` | ❌ Missing | Ready to implement |
| `memory_usage` | 1143 | ❌ Yes | ✅ `MemoryUsage` | ✅ `MEMORY_USAGE` | ❌ Missing | Ready to implement |
| **Other Server Commands** |
| `fail_over` | 1127 | ❌ Yes | ✅ `FailOver` | ✅ `FAIL_OVER` | ❌ Missing | Ready to implement |
| `lolwut` | 1138 | ❌ Yes | ✅ `Lolwut` | ✅ `LOLWUT` | ❌ Missing | Ready to implement |
| `psync` | 1149 | ❌ Yes | ✅ `PSync` | ✅ `PSYNC` | ❌ Missing | Ready to implement |
| `repl_conf` | 1150 | ❌ Yes | ✅ `ReplConf` | ✅ `REPL_CONF` | ❌ Missing | Ready to implement |
| `replica_of` | 1151 | ❌ Yes | ✅ `ReplicaOf` | ✅ `REPLICA_OF` | ❌ Missing | Ready to implement |
| `restore_asking` | 1152 | ❌ Yes | ✅ `RestoreAsking` | ✅ `RESTORE_ASKING` | ❌ Missing | Ready to implement |
| `role` | 1153 | ❌ Yes | ✅ `Role` | ✅ `ROLE` | ❌ Missing | Ready to implement |
| `swap_db` | 1160 | ❌ Yes | ✅ `SwapDb` | ✅ `SWAP_DB` | ❌ Missing | Ready to implement |

### Stream Commands - Missing Implementation

| Command | ID | Missing? | Protobuf Enum | RequestType Enum | Implementation | Notes |
|---------|-----|----------|---------------|------------------|----------------|-------|
| `xsetid` | 1420 | ❌ Yes | ✅ `XSetId` | ✅ `X_SET_ID` | ⚠️ Commented out | Waiting for backend support |

### Transaction Commands - Recently Implemented ✅

| Command | ID | Missing? | Protobuf Enum | RequestType Enum | Implementation | Notes |
|---------|-----|----------|---------------|------------------|----------------|-------|
| `discard` | 1601 | ✅ No | ❌ Not present | ✅ `DISCARD` | ✅ Implemented | Not in protobuf enum |
| `exec` | 1602 | ✅ No | ❌ Not present | ✅ `EXEC` | ✅ Implemented | Not in protobuf enum |
| `multi` | 1603 | ✅ No | ❌ Not present | ✅ `MULTI` | ✅ Implemented | Not in protobuf enum |
| `unwatch` | 1604 | ✅ No | ✅ `UnWatch` | ✅ `UNWATCH` | ✅ Implemented | Present in protobuf |
| `watch` | 1605 | ✅ No | ✅ `Watch` | ✅ `WATCH` | ✅ Implemented | Present in protobuf |

### Sentinel Commands - Not in Enums

| Command | ID | Missing? | Protobuf Enum | RequestType Enum | Implementation | Notes |
|---------|-----|----------|---------------|------------------|----------------|-------|
| `SENTINEL GET-MASTER-ADDR-BY-NAME` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL MASTERS` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL REPLICAS` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL SENTINELS` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL FAILOVER` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL MONITOR` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL REMOVE` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL SET` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL CKQUORUM` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL FLUSHCONFIG` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL INFO-CACHE` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL RESET` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL SIMULATE-FAILURE` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |
| `SENTINEL TILT` | - | ❌ Yes | ❌ Not present | ❌ Not present | ❌ Missing | Need protobuf support first |