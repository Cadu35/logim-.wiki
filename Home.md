<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Formulario login </title>
    <style>
body{
            font-family: Arial, Helvetica, sans-serif;
            background-image: linear-gradient(to right, rgb(78, 201, 231), rgb(186, 136, 252));
        }
    
        .box{
            color: rgb(252, 252, 252);
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%,-50%);
            background-color: rgba(0, 0, 0, 0.6);
            padding: 15px;
            border-radius: 15px;
            width: 20%;
        }
        fieldset{
                  border: 1px solid dodgerblue;
        }
        legend{
            border: 1px solid dodgerblue;
            padding: 10px;
            text-align: center;
            background-color: dodgerblue;
            border-radius: 8px;
        }
        .inputbox{
            position: relative;
        }
        .inputuser{
            background: none ;
            border: none;
            border-bottom: 1px solid rgb(255, 255, 255);
            outline: none;
            color: rgb(131, 157, 241);
            font-size: 15px ;
            width: 100% ;
            letter-spacing: 2px ;
        }
        .labelinput{
            position: absolute;
            top: 0px;
            left: 0px;
            pointer-events: none;
            transition: .5s;
        }
        .inputuser:focus ~ .labelinput,
        .inputuser:valid ~ .labelinput{
            top: -20px;
            font-size: 12px;
            color: dodgerblue;
        }

        #submit{
            background-image: linear-gradient(to right,rgb(0, 92, 197), rgb(90, 20, 220));
            width: 100%;
            border: none;
            padding: 15px;
            color: white;
            font-size: 15px;
            cursor: pointer;
            border-radius: 10px;
        }
        #submit:hover{
            background-image: linear-gradient(to right,rgb(0, 80, 172), rgb(80, 19, 195));
        }

    </style>
</head>
<body>
    <div class="box">
        <form action=""> 
            <fieldset>
                <legend><b>Cadastro de Clientes</b> </legend>
              <br>
              <div class="inputbox">
                <input type="text" name="nome" id="nome" class="inputuser" required>
                <label for="nome" class="labelinput">Nome Completo</label>
              </div>

              <br>
              <div class="inputbox">
                <input type="password" name="nome" id="nome" class="inputuser" required>
                <label for="nome" class="labelinput">Senha</label>
              </div>

              <br>
              <div class="inputbox">
                <input type="text" name="email" id="email" class="inputuser" required>
                <label for="nome"class="labelinput">Email</label>
              </div>
              <br>
                <div class="inputbox">
                <input type="tel" name="telefone" id="telefone" class="inputuser" required>
                <label for="nome" class="labelinput">Telefone</label>
              </div>
                <p> sexo: </p>
        <input type="radio" id="feminino" name="genero" value="feminino" required>
        <label for="feminino">Feminino</label>
       <br>
        <input type="radio" id=Masculino" name="genero" value="Masculinos" required>
        <label for="feminino">Masculino</label>
        <br>
     
        <input type="radio" id=outros" name="genero" value="outros" required>
        <label for="feminino">Outros</label>
         <br>
         <br>
          <div class="inputbox">
         <label for="data de nacimento">Data de nacimento:</label>
          <input type="date" name="Data de nacimento " id="data de nacimento" class="inputuser" required>
          </div>

          <br><br><br>
 

         <div class="inputbox">
          <input type="text" name="Endereço" id="Endereço" class="inputuser" required>
          <label for="Endereços" class="labelinput">Endereço</label>
       </div>
          
        <br>
        <div class="inputbox">
          <input type="text" name="CEP" id="CEP" class="inputuser" required>
          <label for="CEP"class="labelinput">CEP</label>
        </div>
        <br>
          <div class="inputbox">
          <input type="text" name="Referencia" id="Referencia" class="inputuser" required>
          <label for="Referencia"class="labelinput">Referencia</label>
      

        </div>
          
            <br>

            <input type="submit" name="submit" id="submit">
       
            </fieldset>
        </form>
    </div>
</body>
</html>

