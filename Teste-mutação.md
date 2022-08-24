run test-compile org.pitest:pitest-maven:mutationCoverage -DtimeoutCostant=60000

no pom.xml
	<plugin>
    		<groupId>org.pitest</groupId>
                <artifactId>pitest-maven</artifactId>
                <version>1.7.1</version>
                <configuration>
        			<targetClasses>
        			
            			<param>br.com.apte.sorteio.service.*</param>
        			</targetClasses>
        			<targetTests>
            			<param>br.com.apte.sorteio.service.*</param>
					</targetTests>
     			</configuration>
 			</plugin>