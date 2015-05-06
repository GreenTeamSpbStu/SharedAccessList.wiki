запрос:

https://fwallet.tk:25565/invitation.accept?token=b07fce5a72b3f2fcfc3f39623b50fe36&id=1

лог сервера:

org.hibernate.TransactionException: Transaction not successfully started
        at org.hibernate.engine.transaction.spi.AbstractTransactionImpl.rollback(AbstractTransactionImpl.java:202)
        at server.core.HttpApiMehodImpl.prepareAnswer(HttpApiMehodImpl.java:70)
        at server.core.HttpApiMehodImpl.access$000(HttpApiMehodImpl.java:14)
        at server.core.HttpApiMehodImpl$1.handle(HttpApiMehodImpl.java:46)
        at com.sun.net.httpserver.Filter$Chain.doFilter(Filter.java:79)
        at sun.net.httpserver.AuthFilter.doFilter(AuthFilter.java:83)
        at com.sun.net.httpserver.Filter$Chain.doFilter(Filter.java:82)
        at sun.net.httpserver.ServerImpl$Exchange$LinkHandler.handle(ServerImpl.java:675)
        at com.sun.net.httpserver.Filter$Chain.doFilter(Filter.java:79)
        at sun.net.httpserver.ServerImpl$Exchange.run(ServerImpl.java:645)
        at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1142)
        at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:617)
        at java.lang.Thread.run(Thread.java:745)

если это ок, просто удалите
