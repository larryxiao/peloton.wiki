* ResType for PortalExec (column name, value)
   * typedef std::pair<std::vector<char>, std::vector<char>> ResType;
   * virtual int Exec(const char *query, std::vector<ResType> &res, std::string &errMsg)
     * Returns 0 for success and 1 for error

* int PortalDesc(const char *table_name,std::vector<FieldInfoType> &field_info, std::string &errMsg)
  * # of attributes = length(filed_info)
  * typedef std::tuple<std::string, std::string, int> FieldInfoType;
  * FieldInfoType(field name, field data type (int, float, etc), field size)

* int InitBindPrepStmt(const char *query, std::vector<std::pair<int, std::string>> parameters, void ** stmt, std::string &errMsg);
  * Send templated query
  * Parameters < (parameter type in int), (parameter value)>
  * **stmt - returned statement
  * NOTE: Get parameter data type id from mapping table <string to int> in database.h

* int ExecPrepStmt(void *stmt, std::vector<ResType> &res, std::string &errMsg)
  * ResType: std pair <filed_name, field_type>