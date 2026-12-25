# Lab Packet Tracer — VLAN, Inter-VLAN e ACL

Laboratório prático no Cisco Packet Tracer, montado do zero: separar uma rede física em duas redes lógicas (Administração e TI), fazer as duas conversarem pelo roteador (*router-on-a-stick*) e depois controlar esse tráfego com uma ACL estendida cirúrgica.

## Topologia

```
                 Router0
           Gig0/0/0 (trunk 802.1Q)
                    │
                 Switch0 ──── trunk ──── Switch1
                /      \                /      \
        Adm (VLAN 10)  TI (VLAN 20)  adm (VLAN 10)  ti (VLAN 20)
        192.168.10.2   192.168.20.3  192.168.10.4   192.168.20.5
```

![Topologia Router0, Switch0 e Switch1](imagens/topologia.jpg)

## Plano de endereçamento

| VLAN | Nome | Rede | Gateway (subinterface) | Hosts |
|---|---|---|---|---|
| 10 | administracao | 192.168.10.0/24 | 192.168.10.1 (Gig0/0/0.10) | Adm .2 · adm .4 |
| 20 | ti | 192.168.20.0/24 | 192.168.20.1 (Gig0/0/0.20) | TI .3 · ti .5 |

Máscara 255.255.255.0 em todos. Cada host aponta para o gateway da sua VLAN.

## Parte 1 — VLANs, trunks e inter-VLAN

### Criar as VLANs (nos dois switches)

```
enable
configure terminal
vlan 10
 name administracao
vlan 20
 name ti
end
show vlan brief
```

### Portas de acesso

```
! Switch0 — Adm na VLAN 10 (Fa0/10), TI na VLAN 20 (Fa0/1)
conf t
interface fa0/10
 switchport mode access
 switchport access vlan 10
interface fa0/1
 switchport mode access
 switchport access vlan 20
end

! Switch1 — adm na VLAN 10 (Fa0/3), ti na VLAN 20 (Fa0/2)
conf t
interface fa0/3
 switchport mode access
 switchport access vlan 10
interface fa0/2
 switchport mode access
 switchport access vlan 20
end
```

### Trunks

```
! Entre switches: Switch0 Fa0/2 <-> Switch1 Fa0/1
! Para o roteador: Switch0 Gig0/1 <-> Router0 Gig0/0/0
conf t
interface fa0/2
 switchport mode trunk
interface gig0/1
 switchport mode trunk
end
show interfaces trunk
```

### Roteador — subinterfaces (router-on-a-stick)

O IP sai da interface física; quem tem IP são as subinterfaces. O `encapsulation dot1Q` vem **antes** do `ip address` — sem ele o roteador recusa o endereço.

```
enable
conf t
interface gig0/0/0
 no ip address
 no shutdown
interface gig0/0/0.10
 encapsulation dot1Q 10
 ip address 192.168.10.1 255.255.255.0
interface gig0/0/0.20
 encapsulation dot1Q 20
 ip address 192.168.20.1 255.255.255.0
end
show ip interface brief
```

### Testes da Parte 1 (validados)

- ✅ Ping intra-VLAN 10 (Adm → adm) e intra-VLAN 20 (TI → ti), atravessando os dois switches pelo trunk.
- ✅ Ping para o gateway de cada VLAN.
- ✅ Ping inter-VLAN Adm 192.168.10.2 → TI 192.168.20.3 respondendo com **TTL=127** (o TTL decrementado prova que o pacote passou pelo roteador).

![Ping inter-VLAN da Administração para a TI com TTL=127](imagens/ping-intervlan.jpg)

## Parte 2 — ACL estendida

**Missão:** bloquear somente o ping (ICMP) do host 192.168.10.2 para o host 192.168.20.3, sem quebrar o restante da comunicação.

```
conf t
access-list 100 deny icmp host 192.168.10.2 host 192.168.20.3
access-list 100 permit ip any any
interface gig0/0/0.20
 ip access-group 100 out
end
show access-lists
```

- `host` substitui a máscara curinga quando o alvo é um único endereço.
- A linha `permit ip any any` é obrigatória: no fim de toda ACL existe um **deny implícito** que bloqueia tudo o que não foi permitido antes. Sem o permit, o bloqueio vaza para os outros hosts (foi o primeiro erro deste lab: o 20.5 também caiu).
- A ACL é aplicada na **saída** da subinterface de destino (.20, VLAN da TI).

![show access-lists com deny + permit](imagens/acl-show-access-lists.jpg)

![Aplicação da ACL na subinterface](imagens/acl-aplicacao.jpg)

### Testes da Parte 2 (validados)

- ✅ Ping 192.168.10.2 → 192.168.20.3: **destination host unreachable** (bloqueado pela ACL).
- ✅ Ping 192.168.10.2 → 192.168.20.2/20.5: responde normalmente (TTL=127) — o restante da rede não foi afetado.

![Ping bloqueado para 20.3 e liberado para 20.2](imagens/ping-bloqueado-e-liberado.jpg)

## Lições do lab

1. **Deny implícito:** ACL só com `deny` bloqueia todo o resto. Sempre fechar com `permit ip any any` quando a intenção é bloquear só um fluxo.
2. **Ordem nas subinterfaces:** `encapsulation dot1Q <vlan>` antes do `ip address`; sem isso a subinterface fica `unassigned` e nenhum ping inter-VLAN passa (e a ACL mostra zero matches, porque o tráfego nem chega nela).
3. **Diagnóstico por eliminação:** tirar a ACL e o ping continuar falhando prova que o problema é caminho (VLAN/trunk/subinterface), não a lista. Contadores em `show access-lists` dizem se o tráfego está batendo na ACL.
4. **Porta de acesso** pertence a uma VLAN só, sem etiqueta; **trunk** carrega várias VLANs com etiqueta 802.1Q no mesmo cabo.
