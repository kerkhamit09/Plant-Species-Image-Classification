# Aquatic Plant-Species-Image-Classification

Brief Description
This project is an image classification system that automatically identifies 20 different types of aquatic plants. Using a camera or uploaded image, the system recognizes plant species in seconds similar to how plant identification apps work.
The model was trained with 5,000 images (250 photos of each plant type) using Google's Teachable Machine platform. It can recognize plants from photos taken at different angles, lighting conditions, and growth stages.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/08b4e22c-dedc-4853-bc13-59c4506102c0" />



**Model Has**<br>

Epoch: 50<br>

Batch Size: 16<br>

Learning Rate: 0.001<br>

"I chose 50 epochs because the model needs multiple passes through the dataset to learn the features of 20 different classes. A batch size of 16 was selected to balance training efficiency and generalization, ensuring the model updates weights frequently without overloading memory. The learning rate of 0.001 was used as it is a standard value for transfer learning, allowing the model to converge steadily without skipping over the optimal solution. These settings aim to maximize accuracy while minimizing overfitting."<br>

# Under the Hood” Results

<img width="454" height="896" alt="image" src="https://github.com/user-attachments/assets/1eef0d2b-2445-4725-9797-642d82992e01" />

# Plant Species Section
| No. | Common Name                | Scientific Name                     | Image & Description                                                                                                                                                                                                                                                    |
| --- | -------------------------- | ----------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Mangroves                  | *Rhizophora spp.*                   | ![Mangrove](https://www.gardenia.net/wp-content/uploads/2023/05/rhizophora-mangle.webp)<br>Salt-tolerant coastal trees with stilt roots that protect shorelines from erosion.                                                                                          |
| 2   | Guava                      | *Psidium guajava*                   | ![Guava](https://upload.wikimedia.org/wikipedia/commons/thumb/3/35/Guava_fruit_tree.jpg/250px-Guava_fruit_tree.jpg)<br>Tropical fruit tree producing sweet, aromatic fruits rich in vitamin C.                                                                         |
| 3   | Coconut Tree               | *Cocos nucifera*                    | ![Coconut](https://cdn.britannica.com/64/198664-050-83CA9198/coconut-palm-tree-Christmas-Island-Kiribati.jpg)<br>Tall palm tree known for coconuts used for food, oil, and water.                                                                                      |
| 4   | Watery Rose Apple (Tambis) | *Syzygium aqueum*                   | ![Tambis](https://www.nparks.gov.sg/-/media/ffw/migrated/round2/flora/3153/75c8d8bea376403b8686a5aef98ac8d0.jpg)<br>Produces bell-shaped, watery, mildly sweet fruits popular in Southeast Asia.                                                                       |
| 5   | Cherry Blossom Tree        | *Prunus serrulata*                  | ![Cherry Blossom](https://www.gardenia.net/wp-content/uploads/2023/04/N9KsMI818RY4YIZtL1zg9qC6ihHtCi1jXZha219F-780x509.webp)<br>Ornamental tree famous for its beautiful pink spring blossoms.                                                                         |
| 6   | Cherry Fruit Tree          | *Prunus avium*                      | ![Cherry Fruit](https://upload.wikimedia.org/wikipedia/commons/4/49/Prunus_avium_fruit.jpg)<br>Produces sweet or sour cherries commonly eaten fresh or used in desserts.                                                                                               |
| 7   | Jackfruit Tree             | *Artocarpus heterophyllus*          | ![Jackfruit](https://upload.wikimedia.org/wikipedia/commons/thumb/b/ba/Jackfruit_hanging.JPG/960px-Jackfruit_hanging.JPG)<br>Large tropical tree bearing the world's largest tree-borne fruit.                                                                         |
| 8   | Durian Tree                | *Durio zibethinus*                  | ![Durian](https://cdn.britannica.com/77/111777-050-74AA534C/Durian-fruit.jpg)<br>Known as the "king of fruits," famous for its strong aroma and creamy flesh.                                                                                                          |
| 9   | Dragon Fruit Tree          | *Selenicereus undatus*              | ![Dragon Fruit](https://nationwideplants.com/cdn/shop/files/Hylocereus_undatus_cactus.jpg?v=1744722346\&width=1214)<br>A climbing cactus producing vibrant pink fruits with speckled flesh.                                                                            |
| 10  | Breadfruit Tree            | *Artocarpus altilis*                | ![Breadfruit](https://landscapeplants.oregonstate.edu/sites/plantid7/files/plantimage/aralt8511A.jpg)<br>Tropical tree producing starchy fruits often cooked like vegetables.                                                                                          |
| 11  | Apricot Tree               | *Prunus armeniaca*                  | ![Apricot](https://www.gardenia.net/wp-content/uploads/2023/05/Prunus-armeniaca-Harcot.webp)<br>Small tree producing orange, sweet-tart fruits rich in vitamins.                                                                                                       |
| 12  | Nectarine Tree             | *Prunus persica* var. *nucipersica* | ![Nectarine](https://www.gardenia.net/wp-content/uploads/2025/08/ChatGPT-Image-Aug-30-2025-12_37_47-PM.jpg)<br>Produces smooth-skinned fruits similar to peaches.                                                                                                      |
| 13  | Tangerine Tree             | *Citrus reticulata*                 | ![Tangerine](https://www.gardenia.net/wp-content/uploads/2025/04/5-shutterstock_2470180727.jpg)<br>Citrus tree bearing sweet, easy-to-peel orange fruits.                                                                                                              |
| 14  | Star Fruit Tree            | *Averrhoa carambola*                | ![Star Fruit](https://cdn.britannica.com/18/234018-050-295531DC/carambola-hanging-on-a-tree.jpg)<br>Tropical tree producing star-shaped yellow fruits with sweet-sour taste.                                                                                           |
| 15  | Soursop Tree               | *Annona muricata*                   | ![Soursop](https://www.gardenia.net/wp-content/uploads/2025/05/shutterstock_2475898469.jpg)<br>Produces large green fruits with soft, tangy white pulp.                                                                                                                |
| 16  | Acacia Tree                | *Acacia spp.*                       | ![Acacia](https://cdn.britannica.com/62/156362-050-4E8FE282/Acacia-tree-savanna-Zimbabwe.jpg)<br>Drought-resistant tree known for feathery leaves and spreading canopy.                                                                                                |
| 17  | Lanzones Tree              | *Lansium parasiticum*               | ![Lanzones](https://l450v.alamy.com/450v/2wrm4th/pile-of-ripe-lanzones-lansium-parasiticum-tropical-fruit-native-to-southeast-asia-widely-cultivate-for-small-round-fruits-its-sweet-and-tangy-2wrm4th.jpg)<br>Bears small, sweet-tart translucent fruits in clusters. |
| 18  | Balete Tree                | *Ficus balete*                      | ![Balete](https://www.insights-philippines.de/guterbalete.jpg)<br>Large fig tree with aerial roots, often associated with folklore.                                                                                                                                    |
| 19  | Talisay Tree               | *Terminalia catappa*                | ![Talisay](https://jerry-coleby-williams.net/wp-content/uploads/2012/10/sea-almond-terminalia-catappa-ela-beach.jpg)<br>Tropical shade tree with layered branches and almond-like seeds.                                                                               |
| 20  | Rain Tree                  | *Samanea saman*                     | ![Rain Tree](https://www.trustbasket.com/cdn/shop/articles/Samanea_saman_Monkey_Pod_tree.jpg?v=1675662265)<br>Massive shade tree with umbrella-shaped canopy and pink flowers.                                                                                         |

# Test the Model (Preview Section)
**TEST 1: Watery Rose Apple(Tambis)**
<img width="1920" height="1080" alt="Screenshot 2026-02-19 163809" src="https://github.com/user-attachments/assets/390a2d3a-920f-4a45-b405-98fdb12923bf" />

**TEST 2:Mangroves**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3cba0279-fbaf-463b-9b82-76e515b9463e" />


**TEST 3:Coconut Tree**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2a84d13c-04bf-48a4-9067-0966b116ed8b" />

**TEST 4:cherry blossom tree**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/74da696f-54f4-4017-9636-28f85d1d9dc7" />

**TEST 5:Cherry fruit tree**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/6106d1a2-7202-4986-97df-13b185476cc5" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/da13ac7a-c1d8-481c-9557-2320c51bf9aa" />


**TEST 6:Jackfruit Tree**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5015083b-da42-4ce7-9644-60fa25cca7d3" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5fc41b24-2ea9-497e-b13d-7b031d6bc3e2" />

**TEST 7:Durian Tree**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5477f1af-9925-44da-bc77-6dcfebbf9d39" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b3092c8c-979e-46d4-b4db-8e5711a8604e" />

**TEST 8:Dragon Fruit Tree**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4e954a71-0bc4-4206-84d9-7dbc72308d15" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/15208a36-7017-4e15-a946-f2111144160d" />

**TEST 9:Apricot tree**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/89ce1b10-8efb-4590-a154-0538babd0aaa" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1623729f-3fb3-43f0-8e18-70bbb8cd57a2" />

**TEST 10:Star Fruit Tree**
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1cb9bc2d-d836-43da-ad64-5851e8e2a452" />
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4beac410-305e-4401-a619-1c1c20f72bb6" />



# Export the Model
<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0bc48e50-d9e4-494a-811c-0e2536877c88" />


# Reflection Questions:

Answer the following questions based on your experience:
1. How did the number of images per class affect your model’s accuracy?
Answer: The number of images per class improved the model’s accuracy because having 250 balanced images for each of the 20 plant species helped the model learn consistent features while reducing class bias, though increasing the dataset further could still improve generalization.
2. Which plant species were most commonly misclassified and why?
Answer: The most commonly misclassified species were visually similar plants such as Cherry Blossom and Cherry Fruit trees, Apricot and Nectarine trees, and sometimes Mangroves and Rain Trees, mainly because they share similar leaf shapes, textures, and overall structure.
3. How did changing the epochs, batch size, or learning rate affect the training results?
Answer: Increasing the epochs improved learning up to around 50 before risking overfitting, a batch size of 16 provided a good balance between stability and efficiency, and a learning rate of 0.001 allowed steady convergence without unstable training.
4. What challenges did you encounter during dataset collection and labeling?
Answer: The main challenges during dataset collection and labeling included finding diverse and high-quality images, dealing with visually similar species, correcting mislabeled images, and managing variations in lighting, angles, and backgrounds.
5. If you were to improve your model, what specific changes would you make and why?
Answer: To improve the model, I would increase the dataset size, apply stronger data augmentation, fine-tune deeper layers of the network, improve image quality control, and conduct more real-world testing to enhance accuracy and robustness.
