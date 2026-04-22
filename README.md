## Репозиторий к [открытому уроку](https://otus.ru/lessons/symfony/#event-7033) курса [Symfony Framework](https://otus.ru/lessons/symfony/)

Автор: [Сергей Петров](mailto:cl@coders-lair.com)

# Symfony Workflow: конечный автомат для реализации бизнес-логики

### Сборка проекта и зависимостей

1. Создаём и запускаем контейнеры командой `docker compose up -d`
2. Подключаемся к контейнеру `php`: `docker exec -it pl-php-symfony bash`

Выполняем в подключённом контейнере

1. `composer install` для этого репозитория
2. Выполняем миграцию для БД: `php bin/console doctrine:migrations:migrate`

### Проверка работоспособности

* Главная страница демо - http://localhost:17777

### Устанавливаем Workflow

1. Ставим пакет в контейнере
    ```shell
    composer require symfony/workflow
    ```
2. Проверяем, что всё поставилось
    ```shell
    php bin/console list workflow
    ```
   Видим, что команда появилась

### Кофигурация Workflow

1. Исправляем файл `config/packages/workflow.yaml`
   ```yaml
   framework:
       workflows:
           order_processing:
               type: state_machine
               marking_store:
                   type: method
                   property: status
               supports:
                   - App\Entity\OrderEntity
               initial_marking: new
               places:
                   - new
                   - paid
                   - shipped
                   - delivered
                   - cancelled
               transitions:
                   pay:
                       from: new
                       to: paid
                   ship:
                       from: paid
                       to: shipped
                   deliver:
                       from: shipped
                       to: delivered
                   cancel:
                       from: [new, paid]
                       to: cancelled
   ```
2. Проверка и экспорт в mermaid
   ```shell
   php bin/console workflow:dump order_processing --dump-format=mermaid
   ```
   Видим вывод диаграммы

### Устанавливаем Twig

1. Ставим пакет в контейнере
    ```shell
    composer require symfony/twig-bundle
    ```

### Добавляем контроллер

1. Создаём класс `App\Controller\OrderController`
   ```php
   <?php
   
   namespace App\Controller;
   
   use App\Entity\OrderEntity;
   use App\Repository\OrderEntityRepository;
   use Doctrine\ORM\EntityManagerInterface;
   use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
   use Symfony\Component\HttpFoundation\Request;
   use Symfony\Component\HttpFoundation\Response;
   use Symfony\Component\Routing\Attribute\Route;
   use Symfony\Component\Workflow\WorkflowInterface;
   
   #[Route('/order')]
   class OrderController extends AbstractController
   {
       #[Route('/', name: 'order_index')]
       public function index(OrderEntityRepository $repository): Response
       {
           return $this->render('order/index.html.twig', [
               'orders' => $repository->findAll(),
           ]);
       }
   
       #[Route('/create', name: 'order_create', methods: ['POST'])]
       public function create(Request $request, EntityManagerInterface $em): Response
       {
           $total = (float)$request->request->get('total', 0);
           $order = new OrderEntity($total);
   
           $em->persist($order);
           $em->flush();
   
           return $this->redirectToRoute('order_index');
       }
   
       #[Route('/{id}/transition/{transition}', name: 'order_transition', methods: ['POST'])]
       public function transition(
           OrderEntity $order,
           string $transition,
           WorkflowInterface $orderProcessingStateMachine,
           EntityManagerInterface $em,
       ): Response {
           $orderProcessingStateMachine->apply($order, $transition);
           $em->flush();
   
           return $this->redirectToRoute('order_index');
       }
   }
   ```
   > Можно проверить: `php bin/console debug:router`

2. Исправляем базовый шаблон `app/templates/base.html.twig`
   ```html
   <!DOCTYPE html>
   <html>
   <head>
       <meta charset="UTF-8">
       <meta name="viewport" content="width=device-width, initial-scale=1">
       <title>{% block title %}Symfony Public Lesson - Workflow Demo{% endblock %}</title>
       <style>
           body {
               font-family: sans-serif;
               max-width: 900px;
               margin: 40px auto;
               padding: 0 20px;
           }
   
           table {
               border-collapse: collapse;
               width: 100%;
               margin-top: 20px;
           }
   
           th, td {
               border: 1px solid #ddd;
               padding: 8px 12px;
               text-align: left;
           }
   
           th {
               background: #f5f5f5;
           }
   
           .btn {
               display: inline-block;
               padding: 4px 12px;
               margin: 2px;
               border: none;
               border-radius: 4px;
               cursor: pointer;
               font-size: 14px;
               text-decoration: none;
               color: #fff;
           }
   
           .btn-pay {
               background: #2e7d32;
           }
   
           .btn-ship {
               background: #1565c0;
           }
   
           .btn-deliver {
               background: #6a1b9a;
           }
   
           .btn-cancel {
               background: #c62828;
           }
   
           .btn-create {
               background: #333;
               padding: 8px 20px;
               font-size: 16px;
           }
   
           .status {
               display: inline-block;
               padding: 2px 10px;
               border-radius: 12px;
               font-size: 13px;
               font-weight: bold;
           }
   
           .status-new {
               background: #e3f2fd;
               color: #1565c0;
           }
   
           .status-paid {
               background: #e8f5e9;
               color: #2e7d32;
           }
   
           .status-shipped {
               background: #f3e5f5;
               color: #6a1b9a;
           }
   
           .status-delivered {
               background: #e0e0e0;
               color: #333;
           }
   
           .status-cancelled {
               background: #ffebee;
               color: #c62828;
           }
   
           .create-form {
               margin-top: 20px;
           }
   
           .create-form input {
               padding: 8px;
               font-size: 16px;
               width: 120px;
           }
   
           h1 {
               margin-bottom: 0;
           }
       </style>
   </head>
   <body>
   {% block body %}{% endblock %}
   </body>
   </html>
   ```

3. Создаём шаблон `templates/order/index.html.twig`
   ```html
   {% extends 'base.html.twig' %}
   
   {% block title %}Заказы — Workflow Demo{% endblock %}
   
   {% block body %}
   <h1>Заказы</h1>
   
   <table>
      <thead>
      <tr>
         <th>ID</th>
         <th>Сумма</th>
         <th>Статус</th>
         <th>Создан</th>
         <th>Действия</th>
      </tr>
      </thead>
      <tbody>
      {% for order in orders %}
      <tr>
         <td>{{ order.id }}</td>
         <td>{{ order.total | number_format(2, '.', ' ') }} ₽</td>
         <td>
                           <span class="status status-{{ order.status }}">
                               {{ order.status }}
                           </span>
         </td>
         <td>{{ order.createdAt | date('H:i:s') }}</td>
         <td>
            {% for transition in workflow_transitions(order, 'order_processing') %}
            <form method="post"
                  action="{{ path('order_transition', {id: order.id, transition: transition.name}) }}"
                  style="display: inline;">
               <button type="submit" class="btn btn-{{ transition.name }}">
                  {{ transition.name }}
               </button>
            </form>
            {% else %}
            <em>—</em>
            {% endfor %}
         </td>
      </tr>
      {% else %}
      <tr>
         <td colspan="5">Заказов пока нет</td>
      </tr>
      {% endfor %}
      </tbody>
   </table>
   
   <div class="create-form">
      <form method="post" action="{{ path('order_create') }}">
         <label for="order-sum">
            <input id="order-sum" type="number" name="total" placeholder="Сумма" step="0.01" min="0" value="1500">
         </label>
         <button type="submit" class="btn btn-create">Создать заказ</button>
      </form>
   </div>
   {% endblock %}
   ```

4. Открываем в браузере http://localhost:17777/order/, видим пустую таблицу заказов.
5. Добавляем запись, пробуем пройти по шагам: (pay - ship - deliver), (pay - cancel) и т.п.
6. Добавляем новую запись. Из postman-коллекции пробуем выполнить запрос
   `/{id}/transition/{transition} - deliver (500)`, видим,
   что возвращается `500` - `Cannot apply transition "deliver" on workflow "order_processing".`
   > В качестве `id` подставляем `id` реально существующей записи из БД

## Добавляем Guard Listener

1. Создаём класс `App\EventListener\OrderGuardListener`
   ```php
   <?php
   
   namespace App\EventListener;
   
   use App\Entity\OrderEntity;
   use Symfony\Component\EventDispatcher\Attribute\AsEventListener;
   use Symfony\Component\Workflow\Event\GuardEvent;
   
   #[AsEventListener(event: 'workflow.order_processing.guard.pay')]
   class OrderGuardListener
   {
       public function __invoke(GuardEvent $event): void
       {
           /** @var OrderEntity $order */
           $order = $event->getSubject();
   
           if ($order->getTotal() <= 0) {
               $event->setBlocked(true, 'Нельзя оплатить заказ с нулевой суммой');
           }
       }
   }
   ```
2. В контроллере `App\Controller\OrderController` исправляем метод `transition`
   ```php
   #[Route('/{id}/transition/{transition}', name: 'order_transition', methods: ['POST'])]
   public function transition(
       OrderEntity $order,
       string $transition,
       WorkflowInterface $orderProcessingStateMachine,
       EntityManagerInterface $em,
   ): Response {
       if (!$orderProcessingStateMachine->can($order, $transition)) {
           $blockers = $orderProcessingStateMachine->buildTransitionBlockerList($order, $transition);
   
           foreach ($blockers as $blocker) {
               $this->addFlash('error', $blocker->getMessage());
           }
   
           return $this->redirectToRoute('order_index');
       }
   
       $orderProcessingStateMachine->apply($order, $transition);
       $em->flush();
   
       return $this->redirectToRoute('order_index');
   }
   ```
3. В шаблон `templates/order/index.html.twig` добавляем flash-сообщение после заголовка `<h1>Заказы</h1>`
   ```html
       {% for message in app.flashes('error') %}
           <div style="background: #ffebee; color: #c62828; padding: 10px 16px; border-radius: 4px; margin-top: 10px;">
               {{ message }}
           </div>
       {% endfor %}
   ```
4. Создаём новый заказ с нулевой суммой. Из postman-коллекции пробуем выполнить запрос
   `/{id}/transition/{transition} - pay (500)`, видим уже flash-сообщение
   > В качестве `id` подставляем `id` реально существующей записи из БД

## Добавляем визуализацию с Mermaid
1. В контейнере выполняем команду
   ```shell
   php bin/console workflow:dump order_processing --dump-format=mermaid
   ```

2. Исправляем шаблон `templates/order/index.html.twig`. Добавляем перед `перед закрывающим {% endblock %}`
   ```html
   <h2 style="margin-top: 40px;">Граф состояний</h2>
       <div class="mermaid">
       
       </div>
   
       <script src="https://cdn.jsdelivr.net/npm/mermaid/dist/mermaid.min.js"></script>
       <script>mermaid.initialize({startOnLoad: true});</script>
   ```
3. Вставляем вывод команды между `<div>...</div>`
4. Открываем в браузере http://localhost:17777/order/, видим внизу отрендеренную визуализацию графа состояний

## Добавляем логирование переходов

1. Создаём класс `App\EventSubscriber\WorkflowLoggerSubscriber`
   ```php
   <?php
   
   namespace App\EventSubscriber;
   
   use Psr\Log\LoggerInterface;
   use Symfony\Component\EventDispatcher\EventSubscriberInterface;
   use Symfony\Component\Workflow\Event\Event;
   
   readonly class WorkflowLoggerSubscriber implements EventSubscriberInterface
   {
       public function __construct(
           private LoggerInterface $logger,
       ) {
       }
   
       public static function getSubscribedEvents(): array
       {
           return [
               'workflow.order_processing.leave' => 'onLeave',
           ];
       }
   
       public function onLeave(Event $event): void
       {
           $this->logger->alert(
               sprintf(
                   'Заказ (id: "%s") применён переход "%s" с "%s" на "%s"',
                   $event->getSubject()->getId(),
                   $event->getTransition()->getName(),
                   implode(', ', array_keys($event->getMarking()->getPlaces())),
                   implode(', ', $event->getTransition()->getTos())
               )
           );
       }
   }
   ```
2. Открываем в браузере http://localhost:17777/order/, создаём заказ, меняем статусы
3. В `var/log/dev.log` видим `ALERT`'ы с переходами