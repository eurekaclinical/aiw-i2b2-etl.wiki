On occasion, we've needed to rebuild the indices and gather statistics on the ontology tables in an i2b2 metadata schema. Here is Oracle code for doing so:

    select 'alter index '||owner||'.'||index_name ||' rebuild online nologging;'
    from all_indexes
    where owner=upper('metadata_schema_name');

    select 'exec dbms_stats.gather_table_stats('''||owner||''','''||table_name||''')'
    from user_tables
    where owner = upper('metadata_schema_name');