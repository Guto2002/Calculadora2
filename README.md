<%@page contentType="text/html" pageEncoding="UTF-8"%>
<%
    float resultado =0;
    float nro1= 0;
    float nro2= 0;
    if (request.getMethod()=="POST")
    { nro1 = Float.parseFloat(request.getParameter("nro1"));
    nro2 = Float.parseFloat(request.getParameter("nro2"));
        resultado = nro1 = nro2;
        if(request.getParameter("somar")!=null)
        {resultado = nro1+nro2;} }

%>
 <!DOCTYPE html>
<html>
    <head>
        <title>Calculadora</title>
        <meta charset="UTF-8">
        <meta name="viewport" content="width=device-width, initial-scale=1.0">
    </head>
    <body>
        <div>Calculadora simples</div>
        <form method ="post">
            Primeira nro :<br>
            <input type="number" required name="nro1"><br>
            Segundo Nro:<br> 
            <input type="number" required name="nro2"><br><br>    
            <input type="submit" value="Somar" name="somar">
            <br><br> 
            Resultado:<%=resultado%>
        </form></body></html>
       
    </body>
</html>
