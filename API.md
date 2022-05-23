Llamadas a la API:

* /api/museus
* /api/museus/{museu_id}
* /api/museus/?{campo=dato}&?{campo=dato}
* (Petición DELETE) /api/museus/{museu_id}

***

museus (GET)

<table>
    <thead>
        <tr>
            <th colspan=3>Request</th>
        </tr>
        <tr>
            <th colspan=3>GET /api/museu</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Param</td>
            <td>Description</td>
        </tr>
        <tr>
            <td>None</td>
            <td>Devuelve los datos de todos los museos</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan=3>Response: JSON</th>
        </tr>
        <tr>
            <th colspan=3>Request</th>
        </tr>
        <tr>
            <th colspan=3>GET /api/museu</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Param</td>
            <td>Values</td>
            <td>Description</td>
        </tr>
        <tr>
            <td>status</td>
            <td>"OK"/"ERROR"</td>
            <td>Estado interno de la consulta</td>
        </tr>
        <tr>
            <td>None</td>
            <td>None</td>
            <td>Devuelve los datos de todos los museos en formato JSON</td>
        </tr>
    </tbody>
</table>


***

museus/id (GET)

<table>
    <thead>
        <tr>
            <th colspan=3>Request</th>
        </tr>
        <tr>
            <th colspan=3>GET /api/museus/{museu_id}</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Param</td>
            <td>Values</td>
            <td>Description</td>
        </tr>
        <tr>
            <td>museu_id</td>
            <td>Integer</td>
            <td>id del museo del cual queremos ver los datos</td>
        </tr>
    </tbody>
</table>
<table>
    <thead>
        <tr>
            <th colspan=3>Response: JSON</th>
        </tr>
        <tr>
            <th colspan=3>Request</th>
        </tr>
        <tr>
            <th colspan=3>GET /api/museus/{museu_id}</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Param</td>
            <td>Values</td>
            <td>Description</td>
        </tr>
        <tr>
            <td>status</td>
            <td>"OK"/"ERROR"</td>
            <td>Estado interno de la consulta</td>
        </tr>
        <tr>
            <td>museu_id</td>
            <td>Integer</td>
            <td>id del museo del cual queremos ver los datos</td>
        </tr>
    </tbody>
</table>
Test:

    curl http://127.0.0.1:8000/api/museus/2
    {"id":2,"Any":2019,"Indicador":"Visitants","Equipament":"Arxiu Fotogr\u00e0fic de 
    Barcelona","Valor":16469,"Notes_Dades":"","Notes_Equipament":"","Codi_Districte":1,"Nom_Districte":"Ciutat Vella","Codi_Barri":4,"Nom_Barri":"Sant 
    Pere, Santa Caterina i la Ribera","Titularitat":"Municipal","TipusGeneral":"Centres d'exposicions","TipusEquipament":"Arxius","Ambit":"Hist\u00f2ria 
    i mem\u00f2ria","Latitud":41.38687264,"Longitud":2.181806284,"created_at":"2022-05-21T11:33:29.000000Z","updated_at":"2022-05-21T11:33:29.000000Z"}

***

museus (POST)

<table>
    <thead>
        <tr>
            <th colspan=3>Request</th>
        </tr>
        <tr>
            <th colspan=3>POST /api/museus/{datos a insertar}</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Param</td>
            <td>Description</td>
        </tr>
        <tr>
            <td>Todos los datos a insertar</td>
            <td>Inserta en la base de datos un museo/exposición con los datos enviados</td>
        </tr>
    </tbody>
</table>

***

museus/id (DELETE)

<table>
    <thead>
        <tr>
            <th colspan=3>Request</th>
        </tr>
        <tr>
            <th colspan=3>DELETE /api/museus/{museu_id}</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Param</td>
            <td>Values</td>
            <td>Description</td>
        </tr>
        <tr>
            <td>museu_id</td>
            <td>Integer</td>
            <td>id del museo del cual queremos eliminar</td>
        </tr>
    </tbody>
</table>