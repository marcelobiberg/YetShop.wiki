* Isso criará um invólucro somente leitura em torno da lista privada, portanto, estará protegido contra "atualizações externas".
* Consome menos que List<> pois não terá que copiar todos os itens em uma nova coleção

Exemplo no projeto yet Shop ( \Yet.Core\Entidades\PedidoAgregar\Pedido.cs )
![image](https://user-images.githubusercontent.com/13973962/92270576-ace25d80-eebc-11ea-8474-12cda7dcfc56.png)

Referência:
* "List<T>.AsReadOnly Method":https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1.asreadonly?redirectedfrom=MSDN&view=netcore-3.1#System_Collections_Generic_List_1_AsReadOnly