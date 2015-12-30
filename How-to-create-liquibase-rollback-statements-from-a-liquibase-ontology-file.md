Auto-create liquibase rollback statements from a liquibase file containing statements for populating an i2b2 ontology table (the table must have the Eureka-specific extra columns)


    grep EK_UNIQUE_ID <changelog-filename>.xml | 
    sed -n 's/\<column name=\"EK_UNIQUE_ID\" value=\"\([^\"]*\)\"\/\>/DELETE FROM 
    EK_UNIQUE_IDS WHERE EK_UNIQUE_ID='\''\1\'\'';/p' | awk '{gsub(/^ +| +$/,"")} {print $0}' | 
    sort | uniq > /tmp/out.txt

    grep M_APPLIED_PATH <changelog-filename>.xml | 
    sed -n 's/\<column name=\"M_APPLIED_PATH\" value=\"\([^"]*\)\"\/\>/DELETE FROM 
    EK_MED_ORDERS WHERE M_APPLIED_PATH='\''\1'\'';/p' | 
    sort | uniq | awk '{gsub(/^ +| +$/,"")} {print $0}' | sort | uniq > /tmp/out.txt