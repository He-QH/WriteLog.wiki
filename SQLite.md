使用异步的方法+SemaphoreSlim
```
 public class SQLiteHelper
    {
        public enum AlarmType
        {
            EXCEPTION,
            CRITICAL_ERROR,
            WARNING
        }
        public struct ErrMsg
        {
          public  AlarmType alarmType;
           public string msg; 
        }
        public struct LogMsg
        {
          public  string module;
            public string msg;
        }
        private string connectionString;
        private string dbFilePath; // 存储数据库文件的路径
        private int _maxSizeInBytes = 10 * 1024 * 1024; // 10MB
        public ConcurrentQueue<LogMsg> logQueue = new ConcurrentQueue<LogMsg>();
        public ConcurrentQueue<ErrMsg> aralmQueue = new ConcurrentQueue<ErrMsg>();
        private readonly SemaphoreSlim _semaphoreLog = new SemaphoreSlim(1);
        private readonly SemaphoreSlim _semaphoreAlarm = new SemaphoreSlim(1);
        private readonly CancellationTokenSource _ctsLog = new CancellationTokenSource();
        private readonly CancellationTokenSource _ctsAralm = new CancellationTokenSource();

        public SQLiteHelper(string dbPath)
        {
            dbFilePath = Path.Combine(dbPath, $"LogFile.db");
            // 构建连接字符串
            connectionString = $"Data Source={dbFilePath};Version=3;";
            InitializeDatabase();
            Task.Run(()=> {
                WriteLog(_ctsLog.Token);
                WriteAlarm(_ctsAralm.Token);
            });
           
        }
        public void AddLog(LogMsg logMsg)
        {
            logQueue.Enqueue(logMsg);
        }
        public void AddAlarm(ErrMsg errMsg)
        {
            aralmQueue.Enqueue(errMsg);
        }
        public async Task WriteLog(CancellationToken cancellation)
        {
            while (!cancellation.IsCancellationRequested)
            {
                // 尝试从队列中取出日志条目，如果没有则阻塞等待
                if (logQueue.TryDequeue(out var logMsg))
                {
                    await _semaphoreLog.WaitAsync();
                    try
                    {
                        CheckAndCreateNewDatabase();
                        string insertLogQuery = @"
                    INSERT INTO Logs (Module, Message) VALUES (@Module, @Message)";

                        await ExecuteNonQueryAsyc(insertLogQuery,
                            new SQLiteParameter("@Module", logMsg.module),
                            new SQLiteParameter("@Message", logMsg.msg));
                    }
                    catch (Exception ex)
                    {
                        throw new Exception($"Error writing log: {ex.Message}", ex);
                    }
                    finally
                    {
                        _semaphoreLog.Release();
                    }
                }
                else
                {
                    // 如果队列为空，短暂休眠以节省CPU资源
                    await Task.Delay(100);
                }
            }
        }
        public async Task WriteAlarm(CancellationToken cancellation)
        {
            while (!cancellation.IsCancellationRequested)
            {
                // 尝试从队列中取出日志条目，如果没有则阻塞等待
                if (aralmQueue.TryDequeue(out var errMsg))
                {
                    await _semaphoreAlarm.WaitAsync();
                    try
                    {
                        CheckAndCreateNewDatabase();
                        string insertAlarmQuery = @"
            INSERT INTO Alarms (ExceptionType, ErrorMessage) VALUES (@ExceptionType, @ErrorMessage)";

                        await ExecuteNonQueryAsyc(insertAlarmQuery,
                            new SQLiteParameter("@ExceptionType", errMsg.alarmType.ToString()),
                            new SQLiteParameter("@ErrorMessage", errMsg.msg));
                    }
                    catch (Exception ex)
                    {
                        throw new Exception($"Error writing log: {ex.Message}", ex);
                    }
                    finally
                    {
                        _semaphoreAlarm.Release();
                    }
                }
                else
                {
                    // 如果队列为空，我们可以选择短暂休眠以节省CPU资源
                    await Task.Delay(100);
                }
            }
        }
        /// <summary>
        /// 创建各类型日志表格
        /// </summary>
        void InitializeDatabase()
        {
            var queries = new[]
            {
            @"CREATE TABLE IF NOT EXISTS Logs (
                Id INTEGER PRIMARY KEY AUTOINCREMENT,
                Module TEXT NOT NULL,
                Message TEXT NOT NULL,
                Timestamp DATETIME DEFAULT CURRENT_TIMESTAMP)",
            @"CREATE TABLE IF NOT EXISTS Alarms (
                Id INTEGER PRIMARY KEY AUTOINCREMENT,
                ExceptionType TEXT NOT NULL,
                ErrorMessage TEXT NOT NULL,
                Timestamp DATETIME DEFAULT CURRENT_TIMESTAMP)"
            };
            foreach (var query in queries)
            {
                ExecuteNonQueryAsyc(query);
            }
        }

       

 

        /// <summary>
        /// 检测文件是否写满，写满则创建新文件
        /// </summary>
        private void CheckAndCreateNewDatabase()
        {
            if (File.Exists(dbFilePath))
            {
                long fileSize = new FileInfo(dbFilePath).Length;
                if (fileSize >= _maxSizeInBytes)
                {
                    File.Delete(dbFilePath); // 删除旧文件
                    InitializeDatabase();
                }
            }
        }

        /// <summary>
        /// 根据时间范围和列查询指定表的数据
        /// </summary>
        /// <param name="tableName">表名</param>
        /// <param name="startTime">开始时间，格式为 "yyyy-MM-dd HH:mm:ss"</param>
        /// <param name="endTime">结束时间，格式为 "yyyy-MM-dd HH:mm:ss"</param>
        /// <param name="column">要过滤的列名，例如 "Level" 或 "Message"</param>
        /// <param name="value">列的值，例如 "INFO" 或 "Operation completed successfully"</param>
        /// <returns>符合条件的数据</returns>
        public DataTable GetDataFromTable(string tableName, string startTime = null, string endTime = null, string column = null, object value = null)
        {
            List<string> conditions = new List<string>();

            if (!string.IsNullOrEmpty(startTime) && !string.IsNullOrEmpty(endTime))
            {
                conditions.Add($"Timestamp BETWEEN @StartTime AND @EndTime");
            }

            if (!string.IsNullOrEmpty(column) && value != null)
            {
                conditions.Add($"{column} = @Value");
            }

            string whereClause = string.Join(" AND ", conditions);

            string selectQuery = $"SELECT * FROM {tableName}{(string.IsNullOrEmpty(whereClause) ? "" : $" WHERE {whereClause}")}";

            var parameters = new List<SQLiteParameter>();

            if (!string.IsNullOrEmpty(startTime) && !string.IsNullOrEmpty(endTime))
            {
                parameters.Add(new SQLiteParameter("@StartTime", startTime));
                parameters.Add(new SQLiteParameter("@EndTime", endTime));
            }

            if (!string.IsNullOrEmpty(column) && value != null)
            {
                parameters.Add(new SQLiteParameter("@Value", value));
            }

            return ExecuteQuery(selectQuery, parameters.ToArray());
        }

        /// <summary>
        /// 执行非查询命令
        /// </summary>
        /// <param name="sql">SQL语句</param>
        /// <returns>受影响的行数</returns>
        public async Task<int> ExecuteNonQueryAsyc(string sql, params SQLiteParameter[] parameters)
        {
            using (SQLiteConnection connection = new SQLiteConnection(connectionString))
            {
                await connection.OpenAsync();
                using (SQLiteCommand command = new SQLiteCommand(sql, connection))
                {
                    if (parameters != null)
                    {
                        command.Parameters.AddRange(parameters);
                    }
                    return await  command.ExecuteNonQueryAsync();
                }
            }
        }
        /// <summary>
        /// 执行查询并返回数据表
        /// </summary>
        /// <param name="sql">SQL语句</param>
        /// <returns>DataTable</returns>
        public DataTable ExecuteQuery(string sql, params SQLiteParameter[] parameters)
        {
            using (SQLiteConnection connection = new SQLiteConnection(connectionString))
            {
                connection.Open();
                using (SQLiteDataAdapter adapter = new SQLiteDataAdapter(sql, connection))
                {
                    if (parameters != null)
                    {
                        adapter.SelectCommand.Parameters.AddRange(parameters);
                    }
                    DataTable dataTable = new DataTable();
                    adapter.Fill(dataTable);
                    return dataTable;
                }
            }
        }

    }
```
