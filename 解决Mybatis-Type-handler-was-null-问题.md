使用Mybatis更新数据库的时候出现下列问题。  
{"msg":"异常错误：nested exception is org.apache.ibatis.exceptions.PersistenceException: \n### Error updating database. Cause: java.lang.IllegalStateException: Type handler was null on parameter mapping for property 'head'. It was either not specified and/or could not be found for the javaType / jdbcType combination specified.\n### Cause: java.lang.IllegalStateException: Type handler was null on parameter mapping for property 'head'. It was either not specified and/or could not be found for the javaType / jdbcType combination specified.","code":-1}  

EventDao.xml文件出错部分如下，head字段始终报上面错误。
  
        <update id="updateEvent" parameterType="map">
            UPDATE t_event
            <set>
                <if test="tag != null">
                    tag = #{tag},
                </if>
                <if test="head != null">
                    head = #{head},
                </if>
                <if test="content != null">
                    content = #{content},
                </if>
                <if test="position != null">
                    position = if(#{position}=1,1,null),
                </if>
                <if test="ispub != null">
                    ispub = #{ispub},
                </if>
                modifytime=now()
            </set>
            WHERE id=#{eventId}
        </update>
  
强制设置head的javaType后问题得到解决。  


        <if test="head != null">
          head = #{head,javaType=String,jdbcType=VARCHAR},  
        </if>