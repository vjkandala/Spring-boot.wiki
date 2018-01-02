
Junit Test cases : 

@RunWith(MockitoJunitRunner.class)
class MessageJunit{

@InjectMock
MessageServiceImpl message = new MessageServiceImpl();

@Mock
MessageDAO messageDao;

@Test
public void testMessage(){}

}
//End of class

Integration Test cases : 

@Configuration
Class IntegrationConfiguration{
//Class contains bean
@Bean
public EntityManager getEntityManager(){
}
}//End of Class

@ContextConfiguration(loader = AnnotationConfigContextLoader.class, Classes = IntegrationConfiguration.class)
@RunWith(SpringJunitRunner.class)
class MessageTestIntegration{

@Autowire
EntityManager entityManager;

@Test
public void testMessage(){


}

}
